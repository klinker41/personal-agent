---
topic: room-migration-testing
category: knowledge
tags: [knowledge, room-migration-testing]
updated_at: 2026-12-25T07:04:00.579873+00:00
confidence: 0.95
---

# Knowledge: Room-Migration-Testing

- When testing Room migrations in Robolectric using a SupportSQLiteOpenHelper
fixture to build the pre-migration schema, explicitly access `.writableDatabase`
on the helper before opening Room so SQLite actually triggers `onCreate` and
seeds fixture tables prior to executing the migration.

- After bumping Room DB version and updating DAO methods (such as replacing
`getCurrentUser()` with `UserDao.getUser(...)`), regenerate the fork schema with
`compileDebugKotlin` and update Robolectric DAO and migration tests accordingly.
