# NovaPay Zero-Downtime Database Migration Strategy

## 1. The Expand-Contract Pattern
Database migrations in banking are high-risk. To achieve zero downtime for tables with 100M+ rows, we enforce the Expand-Contract pattern for PostgreSQL.

### Phase 1: EXPAND (Backward Compatible)
* Add new columns/tables alongside existing ones.
* Both application version V(N-1) and V(N) can operate against this schema simultaneously.
* Tool: `pgroll` for PostgreSQL to avoid table-level locks.

### Phase 2: MIGRATE (Data Backfill)
* Backfill existing data into the new schema using batch processing.
* Jobs must be idempotent with 100ms throttling between batches to prevent production impact.

### Phase 3: CONTRACT (Irreversible)
* Remove old columns/tables only after ALL services have migrated to V(N).
* This must be a separate deployment with its own Change Advisory Board (CAB) approval gate.

## 2. Version Compatibility Matrix
| App Version | Schema State | Read/Write Target | Safe to Deploy? |
|---|---|---|---|
| V(N-1) | Base | Old Column | Yes |
| V(N-1) | Expanded | Old Column | Yes |
| V(N) | Expanded | New Column | Yes |
| V(N) | Contracted | New Column | Yes |
