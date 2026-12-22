# Archive Bot 🤖

A simple way to spot archived, inaccessible, and inactive repositories in the [Open Source iOS Apps](https://github.com/dkhamsing/open-source-ios-apps) directory.

Archive Bot periodically checks the repositories listed in the directory and publishes its findings below to help keep the list useful and up to date.

## Repository Status Report

This report highlights repositories that may need attention. The stale check uses GitHub's `pushed_at` timestamp (last push), which is not necessarily the date of the latest commit.

<!-- ARCHIVE-BOT:REPORT:START -->

### 🏛️ Archived Repositories

| # | Repository | Status |
|---:|---|---|
| 1 | https://github.com/Alfresco/alfresco-ios-app | Archived |
| 2 | https://github.com/ivan-magda/ios-demo | Archived |

### ⚠️ Stale Repositories (8+ years without recorded push)

> No stale repositories found.

### ‼️ Unavailable Repositories (HTTP 404)

| # | Repository | Result |
|---:|---|---|
| 1 | https://github.com/Mattbusel/chain | Not Found / inaccessible |
| 2 | https://github.com/Mattbusel/ironbook | Not Found / inaccessible |
| 3 | https://github.com/Mattbusel/minder | Not Found / inaccessible |

**Last updated:** December 22, 2026 at 4:46 AM UTC
**Last checked:** December 22, 2026 at 4:46 AM UTC
<!-- ARCHIVE-BOT:REPORT:END -->

## Understanding the Results

- **Archived:** The repository owner has marked the repository as archived on GitHub.
- **Unavailable (HTTP 404):** GitHub returned 404. This may mean the repository was removed, but GitHub can also return 404 for private repositories or resources the token cannot access.
- **Check requiring review:** The API check was inconclusive, for example because of rate limiting, access restrictions, or a network error. These results are not classified as deleted or inactive.
- **Stale:** The repository has not recorded a push within the last eight years. A push timestamp is a proxy for repository activity, not an exact last-commit timestamp.

These findings are indicators for further review, not definitive judgments about a project's usefulness or future. Likewise, an inactive repository may still be functional and useful.

## About This Project

Archive Bot helps maintain the [Open Source iOS Apps](https://github.com/dkhamsing/open-source-ios-apps) directory by identifying repositories that may need a second look.

The report is generated automatically and published in this README so that directory maintainers and readers can review the findings in one place.

---

[Source directory](https://github.com/dkhamsing/open-source-ios-apps) · [Archive Bot source code](https://github.com/csprasad/archive-bot) · [MIT License](LICENSE)
