# Collection statistics

Last updated: 2026-12-02

## Current indexed snapshot

- CSV records: **52**
- Previous snapshot: 45
- Added in current PDF-source batch: 7
- Course-PDF catalogue documents added: 5
- Binary PDF files committed in this batch: **0**
- PDFs identified as license-cleared for future mirroring: 3 ETH Zurich lecture notes
- Public PDF sources catalogued as link-only pending rights review: Chinese and international university sources

## Important transfer limitation

The current execution environment could not retrieve external PDF binary bytes from the source hosts (DNS/network resolution failed). Therefore no PDF binary was committed. This is explicitly different from a successful PDF upload. The three ETH Zurich PDFs have been inspected at the source and their embedded CC licenses verified; they remain approved for mirroring once the binary files can be obtained.

## Counting convention

Count one row as one indexed resource. Do not count every file within a course as a separate resource unless it is an independently useful collection with its own canonical page.

## Quality and rights caveat

The 52 rows are not 52 fully audited courses. Some entries are institutional portals or search endpoints; others are individual course PDFs or public collections. Use the `verification_status` and `license` fields in `resource-database.csv` as the per-record indicators. Public access is not permission to redistribute.

## Next collection targets

1. Obtain and commit the three verified ETH Zurich PDF binaries with attribution and license notices.
2. Identify Chinese course PDFs with explicit file-level open licenses or obtain written permission.
3. Check MIT OCW course-level license pages before mirroring lecture notes.
4. Expand NPTEL, Chinese university, and European university course-level records.
5. Add SHA-256, page count, file size and source revision metadata for each mirrored PDF.
