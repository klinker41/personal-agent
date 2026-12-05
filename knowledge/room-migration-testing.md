---
topic: room-migration-testing
category: knowledge
tags: [knowledge, room-migration-testing]
updated_at: 2026-12-05T07:03:57.521441+00:00
confidence: 0.95
---

# Knowledge: Room-Migration-Testing

- When testing Room migrations in Robolectric using a SupportSQLiteOpenHelper
fixture to build the pre-migration schema, explicitly access `.writableDatabase`
on the helper before opening Room so SQLite actually triggers `onCreate` and
seeds fixture tables prior to executing the migration.
