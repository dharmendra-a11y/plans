# Implementation Plan: Worker Queue for File Upload/Delete/Move Events

## Objective

Create the actual mechanism to sync files from collections. Create a worker that can process these synchronization efficiently and is scalable. Keep logs of update events.

---

## Scope

### In Scope
- Collection file changes get propagated to children following rules in PRO-453 with settings in PRO-528

### Out of Scope
- Semantic map syncing (handled separately per PRO-453)

---

## Requirements Checklist

| # | Requirement | Implementation Status | Location |
|---|-------------|----------------------|----------|
| 1 | Project sync happens automatically | DONE | `ingest_worker.py:1228-1258`, `files/helpers.py:654-680`, `folders/route.py:588-620` |
| 2 | After sync, files are searchable (vectors copied) | DONE | `collection_sync_worker.py:268-332` (`_copy_vectors_for_file`) |
| 3 | User can turn on/off project sync | **TO DO** | Need PATCH endpoint for sync_mode toggle |
| 4 | User can trigger sync events manually | DONE | `POST /collections/{id}/sync/{project_id}/trigger` |
| 5 | User can view logs of sync events | DONE | `GET /collections/{id}/sync-logs`, `GET /knowledge-bases/{id}/sync/logs` |
| 6 | Log entry scoped by project with operation type | DONE | `CollectionSyncLog` model with `linked_project_id`, `operation_type` |

---

## Implementation Notes - Detailed Mapping

### 1. Create Two Workers

#### Worker 1: Dramatiq worker for DELETE, MOVE, ADD events

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Create dramatiq worker | DONE | `app/services/dramatiq/collection_sync_worker.py` |
| Handle ADD events | DONE | `process_file_sync_event()` with `event_type='add'` (line 543-546) |
| Handle DELETE events | DONE | `process_file_sync_event()` with `event_type='delete'` (line 547-550) |
| Handle MOVE events | DONE | `process_file_sync_event()` with `event_type='move'` (line 551-554) |

**Actor Definition (line 452-467):**
```python
@dramatiq.actor(
    time_limit=30 * 60 * 1000,  # 30 minutes
    max_retries=2,
    queue_name="collection_sync",
)
async def process_file_sync_event(
    event_type: str,  # 'add', 'delete', 'move'
    collection_id: str,
    file_id: str,
    file_hash: Optional[str] = None,
    file_name: Optional[str] = None,
    filesystemnode_ids: Optional[List[str]] = None,
    move_details: Optional[dict] = None,
)
```

#### Worker 2: Worker for manual sync trigger

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Create manual sync worker | DONE | `process_manual_sync()` actor (line 744-970) |
| Compare files by hash | DONE | Lines 828-853 build hash sets and compare |
| Add only new files | DONE | Lines 846-848, 866-904 |
| Maintain folder structure | DONE | `_find_or_create_folder_path()` called at line 888-890 |

**Actor Definition (line 744-755):**
```python
@dramatiq.actor(
    time_limit=60 * 60 * 1000,  # 60 minutes
    max_retries=1,
    queue_name="collection_sync",
)
async def process_manual_sync(
    collection_id: str,
    linked_project_id: str,
    triggered_by_user_id: str,
)
```

---

### 2. Event Trigger Points

#### Trigger Point 1: After file ingested successfully in ingestion_worker

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Check if KB is a collection | DONE | `is_collection_kb()` in `sync_trigger.py:23-37` |
| Check collection_sync_links for linked projects | DONE | `has_auto_sync_links()` in `sync_trigger.py:40-59` |
| Feature flag check (collection-sync) | DONE | `is_feature_enabled(FeatureFlag.COLLECTION_SYNC)` at `ingest_worker.py:1233` |
| Send file_id, project_id, collection_id, file_hash | DONE | `trigger_add_sync()` sends all params at `ingest_worker.py:1234-1237` |

**Integration Code (`ingest_worker.py:1228-1258`):**
```python
try:
    from app.constants.feature_flags import FeatureFlag
    from app.dependencies.feature_flags import is_feature_enabled
    from app.services.collection.sync_trigger import trigger_add_sync

    if is_feature_enabled(FeatureFlag.COLLECTION_SYNC):
        sync_triggered = await trigger_add_sync(
            knowledge_base_id=knowledge_base_id,
            file_id=file_id,
            file_name=file_name,
        )
```

#### Trigger Point 2: When file is finally deleted (with embeddings)

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Check if KB is a collection | DONE | Via `trigger_delete_sync()` → `is_collection_kb()` |
| Check collection_sync_links for linked projects | DONE | Via `has_auto_sync_links()` |
| Feature flag check (collection-sync) | DONE | `is_feature_enabled(FeatureFlag.COLLECTION_SYNC)` at `files/helpers.py:659` |
| Send file_id, project_id, collection_id, file_hash | DONE | `trigger_delete_sync()` at `files/helpers.py:661-668` |

**Integration Code (`routes/files/helpers.py:654-680`):**
```python
try:
    from app.constants.feature_flags import FeatureFlag
    from app.dependencies.feature_flags import is_feature_enabled
    from app.services.collection.sync_trigger import trigger_delete_sync

    if is_feature_enabled(FeatureFlag.COLLECTION_SYNC):
        file_info = file_info_for_sync[file_id]
        sync_triggered = await trigger_delete_sync(
            knowledge_base_id=knowledge_base_id,
            file_id=file_id,
            file_hash=file_info["hash"],
            file_name=file_info["name"],
        )
```

#### Trigger Point 3: When user moves files from folder locations

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Check if KB is a collection | DONE | Via `trigger_move_sync()` → `is_collection_kb()` |
| Check collection_sync_links for linked projects | DONE | Via `has_auto_sync_links()` |
| Feature flag check (collection-sync) | DONE | `is_feature_enabled(FeatureFlag.COLLECTION_SYNC)` at `folders/route.py:593` |
| Send filesystemnode_ids + metadata | DONE | `trigger_move_sync()` at `folders/route.py:603-612` |

**Integration Code (`routes/folders/route.py:588-620`):**
```python
from app.constants.feature_flags import FeatureFlag
from app.dependencies.feature_flags import is_feature_enabled
from app.services.collection.sync_trigger import trigger_move_sync

if is_feature_enabled(FeatureFlag.COLLECTION_SYNC):
    for move_result in moved_results:
        # ... get file by filesystemnode_id
        if file:
            sync_triggered = await trigger_move_sync(
                knowledge_base_id=str(knowledge_base_id),
                file_id=str(file.id),
                file_hash=file.blake3_hash,
                move_details={"new_parent_id": str(move_result.new_parent_id)},
            )
```

---

### 3. Processing File Events (Dramatiq Worker)

#### ADD Event Processing

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Get File object by id and knowledge_base_id | DONE | `_get_file_by_id()` at line 102-106 |
| Get all child projects from collection_sync_links | DONE | `_get_auto_sync_links()` at line 88-99 |
| Check if file exists in child (by hash) | DONE | `_get_file_by_hash()` at line 591-592 |
| Put file in same relative path | DONE | `_get_filesystemnode_path()` + `_find_or_create_folder_path()` at lines 611-618 |
| Copy S3 object | DONE | `bucket.copy()` at line 233 in `_copy_file_to_target()` |
| Copy chunks from Weaviate | DONE | `_copy_vectors_for_file()` at lines 268-332 |
| Overwrite sourceid with new file_id | DONE | Line 312: `properties["sourceid"] = str(target_file_id)` |
| Handle edge case: file exists in different location | DONE | Lines 595-608 skip if file exists (doesn't remove/move existing) |

**ADD Processing (`_process_add_event` at lines 578-634):**
```python
async def _process_add_event(session, repo, log_entry, source_file, sync_link):
    # Check if file already exists in target by hash
    existing_file = await _get_file_by_hash(session, source_file.blake3_hash, sync_link.linked_project_id)
    if existing_file:
        await repo.mark_skipped(log_entry.id, f"File already exists in target (id: {existing_file.id})")
        return

    # Get source file path
    path_parts = await _get_filesystemnode_path(session, source_file.filesystemnode_id, ...)

    # Create folder structure in target
    target_parent_id = await _find_or_create_folder_path(session, sync_link.linked_project_id, path_parts)

    # Copy file to target (S3 + vectors + DB records)
    new_file_id = await _copy_file_to_target(session, source_file, sync_link.linked_project_id, target_parent_id)
```

#### DELETE Event Processing

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Check if file exists in child (by hash) | DONE | `_get_file_by_hash()` at line 650-652 |
| If file doesn't exist, return | DONE | Lines 654-666 mark as skipped |
| Delete file, vector, S3, filesystem entry | DONE | `_delete_file_from_kb()` at line 669 |

**DELETE Processing (`_process_delete_event` at lines 637-679):**
```python
async def _process_delete_event(session, repo, log_entry, file_hash, sync_link):
    # Find file by hash in target
    target_file = await _get_file_by_hash(session, file_hash, sync_link.linked_project_id)

    if not target_file:
        await repo.mark_skipped(log_entry.id, "File not found in target project")
        return

    # Delete file from target (vectors + S3 + DB records)
    await _delete_file_from_kb(session, target_file, sync_link.linked_project_id)
```

**Delete Helper (`_delete_file_from_kb` at lines 335-368):**
```python
async def _delete_file_from_kb(session, file, kb_id):
    # 1. Delete vectors
    await _delete_vectors_for_file(kb_id, file.id)

    # 2. Delete storage file
    bucket = storage.from_bucket_type(BucketType.RAW_DOCUMENTS)
    await bucket.remove(f"{kb_id}/{file.id}")

    # 3. Delete file and filesystemnode records
    await session.delete(file)
    # ... delete filesystemnode
```

#### MOVE Event Processing

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Build full path for files | DONE | `_get_filesystemnode_path()` at line 708-709 |
| Find files by hash in child project | DONE | `_get_file_by_hash()` at line 696-698 |
| Put files in same relative path as parent | DONE | `_find_or_create_folder_path()` + update parent_id at lines 713-724 |
| Ignore if no files involved (empty folder move) | DONE | Lines 700-705 skip if no target file |

**MOVE Processing (`_process_move_event` at lines 682-741):**
```python
async def _process_move_event(session, repo, log_entry, source_file, sync_link, move_details):
    # Find corresponding file in target by hash
    target_file = await _get_file_by_hash(session, source_file.blake3_hash, sync_link.linked_project_id)

    if not target_file:
        await repo.mark_skipped(log_entry.id, "File not found in target project for move")
        return

    # Get new path from source
    new_path_parts = await _get_filesystemnode_path(session, source_file.filesystemnode_id, ...)

    # Create new folder structure in target
    new_parent_id = await _find_or_create_folder_path(session, sync_link.linked_project_id, new_path_parts)

    # Update target file's filesystemnode parent
    stmt = update(FilesystemNode).where(...).values(parent_id=new_parent_id)
    await session.execute(stmt)
```

---

### 4. Processing Manual Sync Trigger

| Requirement | Status | Implementation |
|-------------|--------|----------------|
| Compare files by hashes | DONE | Lines 828-843 build `source_hashes` and `target_hashes` dicts |
| Only add new files | DONE | Lines 846-848: `files_to_add = [h for h in source_hashes if h not in target_hashes]` |
| Maintain folder structure | DONE | `_get_filesystemnode_path()` + `_find_or_create_folder_path()` at lines 882-890 |

**Manual Sync Processing (`process_manual_sync` at lines 751-970):**
```python
async def process_manual_sync(collection_id, linked_project_id, triggered_by_user_id):
    # Get all files from collection's snapshot KB
    source_files = await session.execute(select(File).where(File.knowledge_base_id == collection.snapshot_kb_id))

    # Get all files from target project
    target_files = await session.execute(select(File).where(File.knowledge_base_id == linked_project_id))

    # Build hash sets
    source_hashes = {f.blake3_hash: f for f in source_files if f.blake3_hash}
    target_hashes = {f.blake3_hash: f for f in target_files if f.blake3_hash}

    # Files to ADD (in source but not in target)
    files_to_add = [source_hashes[h] for h in source_hashes if h not in target_hashes]

    # Process ADDs with folder structure
    for source_file in files_to_add:
        path_parts = await _get_filesystemnode_path(...)
        target_parent_id = await _find_or_create_folder_path(...)
        new_file_id = await _copy_file_to_target(...)
```

---

## Acceptance Criteria Verification

| Criteria | Status | Evidence |
|----------|--------|----------|
| Sync works for ADD | DONE | `_process_add_event()` + integration in `ingest_worker.py` |
| Sync works for DELETE | DONE | `_process_delete_event()` + integration in `files/helpers.py` |
| Sync works for MOVE | DONE | `_process_move_event()` + integration in `folders/route.py` |
| Manual sync trigger works | DONE | `process_manual_sync()` + `POST /collections/{id}/sync/{project_id}/trigger` |
| Can access logs of sync | DONE | `GET /collections/{id}/sync-logs` + `GET /knowledge-bases/{id}/sync/logs` |
| Entry points properly feature flagged | DONE | All 3 triggers check `FeatureFlag.COLLECTION_SYNC` |

---

## Gaps Remaining

### 1. Toggle Sync Mode API (Requirement #3: "User can turn on/off project sync")

**Status:** NOT IMPLEMENTED

**What's needed:** PATCH endpoint to update `sync_mode` on `CollectionSyncLink`

**Proposed Implementation:**

**File:** `app/routes/collection/route.py`

```python
@router.patch(
    "/{collection_id}/sync-links/{project_id}",
    response_model=UpdateSyncLinkResponse,
    status_code=status.HTTP_200_OK,
)
async def update_sync_link(
    collection_id: UUID,
    project_id: UUID,
    request: UpdateSyncLinkRequest,  # Contains sync_mode field
    current_user: dict = Depends(get_current_user),
    db: AsyncSession = Depends(get_db_service),
):
    """
    Update sync settings. Set sync_mode to:
    - 'auto_sync': Enable automatic sync
    - 'static': Disable automatic sync (manual only)
    - 'selective': Sync only selected folders
    """
```

**File:** `app/routes/collection/schema.py`

```python
class UpdateSyncLinkRequest(BaseModel):
    sync_mode: Optional[str] = Field(None, description="'auto_sync', 'selective', or 'static'")
    selected_node_ids: Optional[List[UUID]] = Field(None, description="For selective mode")
```

---

## Running the Workers

```bash
# Collection Sync Worker (handles both event sync and manual sync)
dramatiq_prom_port=8207 ENV=dev ENV_FILE=.env.local poetry run dramatiq app.services.dramatiq.collection_sync_worker --queues collection_sync --processes 1 --threads 1 --watch .
```

---

## File Reference

| Component | File Path |
|-----------|-----------|
| Main Worker | `app/services/dramatiq/collection_sync_worker.py` |
| Sync Triggers | `app/services/collection/sync_trigger.py` |
| ADD Integration | `app/services/dramatiq/ingest_worker.py:1228-1258` |
| DELETE Integration | `app/routes/files/helpers.py:654-680` |
| MOVE Integration | `app/routes/folders/route.py:588-620` |
| Sync Log Model | `app/database/models/collection.py:388-448` |
| Sync Link Model | `app/database/models/collection.py:320-385` |
| Log Repository | `app/repositories/collection_sync_log_repository.py` |
| Feature Flag | `app/constants/feature_flags.py` (COLLECTION_SYNC) |
| API Routes | `app/routes/collection/route.py` |

---

## Summary

| Category | Count |
|----------|-------|
| Requirements Met | 5/6 |
| Remaining Work | 1 item (PATCH endpoint for sync toggle) |
| Estimated Effort | 2-3 hours |
