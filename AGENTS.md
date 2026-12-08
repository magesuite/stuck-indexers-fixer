# MageSuite_StuckIndexersFixer

## Overview

- Module: `MageSuite_StuckIndexersFixer`
- Namespace: `MageSuite\StuckIndexersFixer`
- Package: `creativestyle/magesuite-stuck-indexers-fixer`
- GitLab repo: `magesuite/stuck-indexers-fixer`
- Project: reusable MageSuite module
- Depends on (none declared in `module.xml`):
  - `Magento_Indexer` / `Magento_Cron`: the `indexer_state` and `mview_state` tables and the cron runner
- Admin config: Advanced > System, group `system/stuck_indexers_fixer` (default scope only)
- ACL: none of its own (core `system` section)
- Config reader: `Helper/Configuration.php`

## Summary

Cron job that unblocks indexers left in a broken state: it resets `mview_state` rows that stayed `working` longer than a threshold (default 120 min) to `idle`, sets `indexer_state` rows stuck in `working` to `invalid` so the next full reindex rebuilds them, and optionally resets every `suspended` mview to `idle`. Each fix is logged to `var/log/stuck_indexers_fixer.log`. Schedule, threshold and both switches are configurable in the admin.

## Features

### 1. Stuck indexer / mview fixer

- Why: indexers interrupted mid-run (killed process, deploy) stay `working` forever and block further indexing
- Entry: `etc/crontab.xml` job `fix_stuck_indexers` (group `default`) -> `Cron/FixStuckIndexers.php` -> `Model/FixStuckIndexers.php`
- Config: `system/stuck_indexers_fixer/is_automatic_fixing_enabled` (default `1`), `threshold_to_mark_indexer_as_stuck` (`120`, minutes), `cron_schedule` (`*/5 * * * *`, read through `<config_path>`)
- DB: direct updates on `mview_state.status` and `indexer_state.status` (`Model/ResourceModel/*State.php`)
- Logic:
  - mview `working` with `updated < NOW() - threshold` -> `idle`
  - indexer `working` with `updated < NOW() - threshold` -> `invalid` (not `valid`: forces a rebuild)
  - age is compared with the DB server's `NOW()`, so it relies on `updated` being in the DB session's time zone
- Gotchas:
  - the cron job itself always runs; the switches are checked inside the model
  - logger is a dedicated Monolog instance wired in `etc/di.xml` (`Logger/Logger.php`, `Logger/Handler.php`), not the system log

### 2. Suspended mview fixer (IPET-1628)

- Why: a third-party mview (`amasty_ogrid_attribute_index`) was sometimes left `suspended`, so its changelog was never processed
- Entry: `Model/FixStuckIndexers::fixSuspendedIndexes()`, runs before the stuck check
- Config: `system/stuck_indexers_fixer/should_enable_suspended_indexes`, default `1`; independent of `is_automatic_fixing_enabled`
- Logic:
  - every `mview_state` row with status `suspended` is set to `idle`, regardless of age
- Gotchas:
  - Magento itself suspends mviews during a full reindex (`Magento\Indexer\Model\Indexer::reindexAll()` suspends the view and resumes it at the end) and `bin/magento indexer:set-status suspended` suspends on purpose; this fixer undoes both on its next run (every 5 min by default), so a long full reindex can have its mview resumed mid-run. Disable the option on projects that suspend indexers deliberately
  - the status is written directly; `Magento\Framework\Mview\View::resume()` is not called

## Known inaccuracies

- `etc/changelog.xml`: first entry has an invalid date `2022-20-01`; no entries after 1.1.1 (MGS-5450, MGS-5885 changes are not listed)
- Table names are passed through the DB adapter's `getTableName()`, not `ResourceConnection::getTableName()`, so a configured table prefix is not applied
- Logger channel name in `etc/di.xml` is misspelled (`studk_indexers_fixer_logger`); harmless
- `README.md` only links to a Confluence page

## Tests

- `Test/Integration/Model/FixStuckIndexersTest.php`: indexer `working` older/younger than the threshold, mview `working` older/younger, mview `suspended` -> `idle` (uses the `catalogsearch_fulltext` rows)
- `vendor/bin/phing tests:integration -Dfolder=vendor/creativestyle/magesuite-stuck-indexers-fixer/Test/` (run as in `mgs-cli`)
- Not covered: the disabled switches, the cron schedule
