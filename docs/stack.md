venv for environment isolation
pdfplumber for primary PDF text and coordinate extraction
Python re for deterministic phone detection and normalization
Pydantic v2 for row validation
pandas for CSV exports, review files, and merge-back handling
SQLite as the source-of-truth database
Tesseract + PyMuPDF only as fallback for broken pages
Final storage

Master storage

extraction.db (SQLite)

Human review

review_queue.csv

Batch quality tracking

batch_stats.csv
Final pipeline
Read PDF with pdfplumber
Detect rows from the report structure
Extract Issue_Date
Extract phone from Contact No zone first
If needed, search same-row glued text/boundary zone
Normalize phone using your Pakistan-number rules
Validate row with Pydantic
Save all rows to SQLite
Export flagged rows to CSV review queue
Merge reviewed corrections back into SQLite
Final phone logic to support in code

Priority order:

03XXXXXXXXX
3XXXXXXXXX → normalize to 03XXXXXXXXX
92XXXXXXXXXX → normalize to 0XXXXXXXXXX
+92XXXXXXXXXX → normalize to 0XXXXXXXXXX

Special rules:

03000067439 = valid
00000000000 = invalid
blank row with no candidate = empty_phone, not review
partial/conflicting/multiple candidates = review
Final validation design

Keep it simple:

Row level

valid
empty
review
invalid

File level

rows detected
rows extracted
valid phone rows
empty phone rows
review rows
invalid rows
issue date parse fail rows

Human QA

review only flagged rows
spot-check a small random sample of accepted rows