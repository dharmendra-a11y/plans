# Implementation Plan: Semantic Map Synchronization from Collections

## Summary

Extend the collection sync system to propagate semantic map changes from parent collections (snapshot KBs) to linked child projects with auto-sync enabled.

## Context

- **Current Branch**: `dharmendra/pro-529-create-worker-queue-for-file-uploaddeletemove-events`
- **Related Commit**: `2b95f2481` - added worker queue foundation
- **Key Finding**: The `collection_sync_worker.py` and sync trigger infrastructure don't exist yet - they need to be created as part of PRO-529

## Propagation Rules

| Event | Parent Action | Child Behavior |
|-------|--------------|----------------|
| `SEMANTIC_MAP_ADD` | Adds term | Add to child if term not already present |
| `SEMANTIC_MAP_UPDATE` | Updates name/synonyms | Update child only if child has that term (match by name) |
| `SEMANTIC_MAP_DELETE` | Deletes term | Delete from child if child has that term |

## Implementation Steps

### Step 1: Add Sync Operation Types to Enums

**File**: `app/database/models/enums.py`

Add new enum after existing enums (~line 328):

```python
class SyncOperationType(enum.Enum):
    """Types of sync operations for collection-to-project synchronization"""
    # File operations
    file_add = "file_add"
    file_delete = "file_delete"
    file_move = "file_move"
    # Semantic map operations
    semantic_map_add = "semantic_map_add"
    semantic_map_update = "semantic_map_update"
    semantic_map_delete = "semantic_map_delete"
    # Manual sync
    manual_sync = "manual_sync"


class SyncLogStatus(enum.Enum):
    """Status of sync log entries"""
    pending = "pending"
    processing = "processing"
    completed = "completed"
    failed = "failed"
    skipped = "skipped"
```

### Step 2: Create Collection Sync Models

**File**: `app/database/models/collection.py` (add to existing file)

Add two new models:

1. **CollectionSyncLink** - Links collection to projects for auto-sync
   - `collection_id` (FK to collections)
   - `target_kb_id` (FK to knowledge_bases)
   - `auto_sync` (Boolean, default True)
   - `sync_files` (Boolean, default True)
   - `sync_semantic_map` (Boolean, default True)
   - Unique constraint on (collection_id, target_kb_id)

2. **CollectionSyncLog** - Audit trail for sync operations
   - `collection_id`, `target_kb_id`
   - `operation_type` (SyncOperationType enum)
   - `source_term_id`, `target_term_id` (for semantic map ops)
   - `term_name` (for audit when term deleted)
   - `status`, `error_message`, `completed_at`

### Step 3: Create Database Migration

**File**: `app/database/migrations/versions/xxx_add_collection_sync_tables.py`

- Create `collection_sync_links` table with indexes
- Create `collection_sync_logs` table with indexes
- Create `syncoperationtype` and `synclogstatus` enums

### Step 4: Create Sync Trigger Service

**File**: `app/services/collection/sync_trigger.py` (new file)

Functions:
- `_get_collection_for_kb(kb_id)` - Check if KB is a collection's snapshot_kb_id
- `_get_auto_sync_links(collection_id)` - Get links with semantic map sync enabled
- `_is_collection_sync_enabled()` - Check feature flag
- `trigger_collection_sync_if_needed(...)` - Core trigger logic
- `trigger_semantic_map_add_sync(kb_id, term_id, term_name, synonyms, description, confidence)`
- `trigger_semantic_map_update_sync(kb_id, term_id, term_name, old_term_name, synonyms, description)`
- `trigger_semantic_map_delete_sync(kb_id, term_id, term_name)`

### Step 5: Create Collection Sync Worker

**File**: `app/services/dramatiq/collection_sync_worker.py` (new file)

- Queue: `collection_sync` (port 8207)
- Actor: `process_semantic_map_sync_event`
- Handlers:
  - `_handle_semantic_map_add()` - Create term in target if not exists
  - `_handle_semantic_map_update()` - Update term in target if exists (match by name)
  - `_handle_semantic_map_delete()` - Delete term from target if exists

**Term Matching Strategy**: By term name (case-insensitive) since terms have different UUIDs across KBs. Uses existing `SemanticTermRepository.get_term_by_name()` and `term_exists_case_insensitive()`.

### Step 6: Add Feature Flag

**File**: `app/constants/feature_flags.py`

Add: `COLLECTION_SYNC = "collection-sync"`

### Step 7: Integrate Triggers into Semantic Map API

**File**: `app/routes/semantic_map/terms.py`

Add trigger calls after:
1. **Create term** (POST `/{kb_id}/terms`) - after successful creation
2. **Update term** (PATCH `/{kb_id}/terms/{term_id}`) - after successful update
3. **Delete term** (DELETE `/{kb_id}/terms/{term_id}`) - BEFORE deletion (need term name)
4. **Bulk delete** (DELETE `/{kb_id}/terms/bulk`) - trigger for each term before deletion

### Step 8: Integrate Triggers into Ingestion Worker

**File**: `app/services/dramatiq/ingest_worker.py`

After semantic map clustering completes (~line 1122), trigger sync for new terms:
- Get newly created term IDs from clustering stats
- Trigger `semantic_map_add` for each new term

### Step 9: Update dramatiq.sh Script

**File**: `scripts/dramatiq.sh`

Add new worker entry:
```bash
# Collection Sync (port 8207)
dramatiq_prom_port=8207 ENV=dev ENV_FILE=.env.local poetry run dramatiq \
  app.services.dramatiq.collection_sync_worker \
  --queues collection_sync --processes 1 --threads 1 --watch .
```

## Critical Files to Modify

| File | Action |
|------|--------|
| `app/database/models/enums.py` | Add SyncOperationType, SyncLogStatus |
| `app/database/models/collection.py` | Add CollectionSyncLink, CollectionSyncLog |
| `app/services/collection/sync_trigger.py` | Create new file |
| `app/services/dramatiq/collection_sync_worker.py` | Create new file |
| `app/routes/semantic_map/terms.py` | Add trigger calls |
| `app/services/dramatiq/ingest_worker.py` | Add trigger after clustering |
| `app/constants/feature_flags.py` | Add COLLECTION_SYNC flag |
| `scripts/dramatiq.sh` | Add collection_sync worker |

## Design Decisions

1. **Term Matching**: By name (case-insensitive) not ID - terms have different UUIDs across KBs
2. **Clusters**: NOT synced - clusters are KB-specific groupings, child projects create their own
3. **Embeddings**: Regenerated on target - ensures consistency with target KB's model
4. **Error Handling**: Non-blocking - sync failures don't block original operations
5. **Feature Flag**: `COLLECTION_SYNC` gates all sync functionality

## Verification Plan

1. **Unit Tests**: Test trigger functions with mock DB
2. **Integration Tests**:
   - Create collection with sync link
   - Add term to parent → verify appears in child
   - Update term in parent → verify updated in child
   - Delete term in parent → verify deleted from child
3. **Manual Testing**:
   - Enable feature flag
   - Create collection from KB with semantic map
   - Link project with auto_sync=true, sync_semantic_map=true
   - Add/update/delete terms via API
   - Verify sync logs show operations
   - Verify terms appear/update/disappear in linked project

## Out of Scope

- Semantic map versioning
- Cluster synchronization
- Embedding synchronization (regenerated on target)
- Bulk sync API endpoint (can be added later)
