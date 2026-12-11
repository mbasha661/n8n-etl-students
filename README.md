# n8n ETL Pipeline for Student Data - Social Eagle Week 3 Day 3

One n8n workflow that takes a messy `students.csv`, cleans it (spaces, capital
letters, duplicates), keeps only the rows that meet a rule, and writes
`students_clean.csv` - start to finish from one click.

## Files

- `students.csv` - my deliberately messy input: 18 rows with extra spaces,
 JOHN vs john, blank emails, one truncated email (`sandhya@`), 3 duplicate
 students and 2 non-enrolled rows.
- `students_clean.csv` - the expected clean output: 10 rows.
- `workflow.json` - the exported n8n workflow in its original design: download
 `students.csv` from Google Drive, clean it, upload `students_clean.csv` back to
 Google Drive. Import it and reconnect your Google Drive credential in both
 Google Drive nodes.
- `workflow-http.json` - the same pipeline with the two Google Drive nodes
 replaced by one HTTP Request node that fetches `students.csv` from this repo,
 so the workflow runs without a Google Drive credential. This is the version
 that was actually executed on my n8n (see below).

## The pipeline

Manual Trigger -> Fetch students.csv (HTTP) -> Extract from File (CSV) ->
Code (trim, title-case names, lowercase emails, strip spaces in emails) ->
Remove Duplicates (by email) -> Filter -> Convert to File (CSV)

The original `workflow.json` has the same nodes, with a Google Drive download
in place of the HTTP Request and a Google Drive upload after Convert to File.

## Run result

Executed on my self-hosted n8n. Every node green, one pass:

- rows in: **18**
- after Remove Duplicates: **15** (3 duplicates removed)
- after the filter: **10**
- output: `students_clean.csv`, 589 bytes

## My filter rule and row counts

Keep only rows where `status = enrolled` **and** the email is not empty
(rows with a missing email are dropped; a truncated address like `sandhya@`
is kept out manually since the format is invalid - noted, not silent).

- Rows in: **18**
- Duplicates removed: **3** (john x2, Priya, arun kumar)
- Filtered out: **5** (divya - pending, no email; sandhya - pending, bad email;
 anitha raj - dropped; revathi - dropped; suresh - no email)
- Rows out: **10**

## How to run

1. In n8n: Workflows -> Import from File -> `workflow-http.json` (or
 `workflow.json` if you want the Google Drive version).
2. The HTTP version needs no credentials: `students.csv` is fetched from this
 repository. Execute the workflow - every node goes green and the last node
 holds `students_clean.csv`.
3. For the Google Drive version, upload `students.csv` to a folder in Google
 Drive, connect "Sign in with Google" on both Google Drive nodes, pick the
 file and folder, then execute.
