# n8n ETL Pipeline for Student Data - Social Eagle Week 3 Day 3

One n8n workflow that takes a messy `students.csv` from Google Drive, cleans
it (spaces, capital letters, duplicates), keeps only the rows that meet a rule,
and writes `students_clean.csv` back to Google Drive - start to finish from
one click.

## Files

- `students.csv` - my deliberately messy input: 18 rows with extra spaces,
  JOHN vs john, blank emails, one truncated email (`sandhya@`), 3 duplicate
  students and 2 non-enrolled rows.
- `students_clean.csv` - the expected clean output: 10 rows.
- `workflow.json` - the exported n8n workflow (import it, then reconnect
  your Google Drive credential in both Google Drive nodes).

## The pipeline

Manual Trigger -> Google Drive (Download students.csv) -> Extract from File
(CSV) -> Code (trim, title-case names, lowercase emails, strip spaces in
emails) -> Remove Duplicates (by email) -> Filter -> Convert to File (CSV) ->
Google Drive (Upload students_clean.csv).

## My filter rule and row counts

Keep only rows where `status = enrolled` **and** the email is not empty
(rows with a missing email are dropped; a truncated address like `sandhya@`
is kept out manually since the format is invalid - noted, not silent).

- Rows in: **18**
- Duplicates removed: **3** (john x2, Priya, arun kumar)
- Filtered out: **4** (divya - no email, sandhya - pending + bad email,
  anitha raj - dropped, revathi - dropped, suresh - no email) -> 5 out
- Rows out: **10**

## How to run

1. Upload `students.csv` to a folder in Google Drive.
2. In n8n: Workflows -> Import from File -> `workflow.json`.
3. Open both Google Drive nodes, connect "Sign in with Google", and pick the
   file/folder from your Drive.
4. Execute workflow - every node green. Open `students_clean.csv` in Drive.
