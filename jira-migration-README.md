# Jira Cloud Migration Recovery

**Finds and repairs data lost when a large Jira instance moved from Data Center to Cloud, comparing every step against the source before anything is released.**

After a large Jira migration, files and fields can go missing or break without anyone noticing. In this case, about 30,000 attachments were missing, about 5,000 images would not open, and rich text fields showed raw HTML tags. Nobody had compared Cloud against the source, so the size of the loss was unknown.

The approach sets a baseline from the source, checks Cloud against it in stages, and repairs each problem once it has been validated.

> This is a portfolio case study by Edge With AIS. The demo uses made-up data, and the client data is private.

## What it does

| Need | What the solution does |
| --- | --- |
| **Find what should have moved** | Runs SQL on the Data Center database to list every expected attachment and field. |
| **Compare in stages** | Runs a chain of Python scripts that check Cloud against that list, one step at a time. |
| **Check each step** | Writes an Excel file per step, which a person checks before it feeds the next script. |
| **Repair safely** | Re-inserts missing attachments with their links intact, replaces broken images from the originals, and releases each fix once it is validated. |
| **Flag what it won't guess** | Leaves five kinds of items for manual review, such as files whose originals are gone. |

## Why it can be trusted

- **Baseline first.** Every check is measured against the source database, not against what Cloud happens to show.
- **No guessing.** The scripts flag items they cannot repair safely instead of changing them.
- **Duplicate-safe.** Each work item is checked before a file is inserted, so re-added files are not duplicated.
- **Corrupt files are replaced.** A file that fails to open is fetched again from Data Center and the bad copy is removed.
- **Demo results are shown.** The demo's before-and-after checks are published in full.

## Engineering overview

The work spans data analysis, migration recovery, scripting and reporting.

### Architecture (high level)

```mermaid
flowchart LR
    DC["Data Center database<br/>SQL baseline"] --> S1["Python compare step"]
    CL["Jira Cloud"] --> S1
    S1 --> X["Excel check file<br/>reviewed by a person"]
    X --> R["Repair script<br/>validated fixes only"]
    R --> CL
    R -. "fetch original" .-> DC
    R -. "hosted during repair" .-> AWS["AWS"]
```

### Stack

| Area | Technology |
| --- | --- |
| Source data | SQL on the Data Center database |
| Scripts | Python |
| Reports | Excel |
| Hosting during repair | AWS |

### Engineering challenges solved

- **Format mismatch.** Most attachments were converted to Jira Cloud's document format before insertion.
- **Files with "/" in their names.** Files uploaded from a Mac were stored in a different location on the server, so the team found those locations and copied the files from there.
- **Damage that keeps happening.** Some scripts were deployed in AWS to stop further loss while the repairs ran.
- **Edits made after the move.** Three fields edited in Cloud after the move are left alone, since a repair would overwrite them.

## Results

All counts are estimates.

- About 30,000 attachments were restored to their original work items, with links intact.
- About 5,000 images that would not open were replaced from the originals.
- Fixes reached users in stages, not in one large release.
- One person completed the work in about four days.

### Demo (120 made-up issues, local file)

| Check | Before | After |
| --- | --- | --- |
| Attachments missing | 45 | 1 |
| Attachments cut short | 9 | 0 |
| Fields showing raw HTML | 112 | 0 |
| Fields missing an image | 10 | 1 |

Sample reconciliation and repair-plan files are available on request.

## Limitations

- The demo runs against a local file, not a live Jira site.
- The results are estimates.
- Five kinds of items are left for manual review by design.

## Lessons

- Treat reconciliation as part of the migration contract.
- Check inside rich text fields, not just the attachment list.
- Open files to confirm they work.
- Stop ongoing damage before repairing old damage.

---

The source code and client details are private. For a demo or a walkthrough, please get in touch.
