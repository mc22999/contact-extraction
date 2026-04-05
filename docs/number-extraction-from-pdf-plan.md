1. Goal and scope

Step 1 should extract only two business fields:

phone_number
Issue_Date

Everything else is support for audit and validation only. Do not widen Step 1 into full-row field extraction, because that would add complexity and increase error risk without helping your immediate duplicate work.

2. Core extraction method

Use a deterministic digital-PDF pipeline as the production method.

Per page:

read text with coordinates
detect the report header once
lock the column zones for Issue_Date and Contact No
group words into rows by y-position
extract only those two target fields plus audit columns

This is the safest method because the samples show whitespace and token boundaries are unreliable, while the report family itself is stable.

3. Phone extraction rule

For each row, use this exact decision order.

Stage A: search the Contact No column zone

Look for candidates in this priority order:

03XXXXXXXXX
3XXXXXXXXX
92XXXXXXXXXX
+92XXXXXXXXXX
Stage B: if Stage A fails, search the passenger/contact boundary zone on the same row

Use the same priority order.

This boundary search must ignore separators completely. Digits may be attached directly to letters, dots, slashes, or words, so the extractor must find the numeric run itself, not depend on spaces. That is necessary because the samples include glued cases like ...5HR03236770677 and SAB03337413932.

4. Phone normalization rule

Normalize only by clear structural rules.

03XXXXXXXXX → keep as is
3XXXXXXXXX → convert to 03XXXXXXXXX
92XXXXXXXXXX → convert to 0XXXXXXXXXX
+92XXXXXXXXXX → convert to 0XXXXXXXXXX

Important honesty note: I did not verify 92..., +92..., or 10-digit 3... examples in the checked samples. I am including them because you explicitly want the plan to support human-entered Pakistan numbers safely. They should be treated as controlled business rules, not as sample-proven patterns.

5. Candidate acceptance rule

A row should be accepted automatically only when there is exactly one valid-looking phone candidate after applying the search order above.

Accept automatically when:

one 03... candidate exists
or, if no 03... exists, one 3... candidate exists
or, if neither exists, one 92... candidate exists
or, if none of the above exists, one +92... candidate exists

Do not guess when:

more than one valid-looking candidate exists in the same row
two different zones produce conflicting candidates
only partial digit groups are present
6. Empty vs review rule

This is the best way to keep review volume low without lowering quality.

Mark as empty_phone
no valid candidate found
no partial candidate found
row otherwise exists, but there is simply no usable phone number visible

These rows should not go to manual review. The samples include such phone-missing rows, so this rule will reduce unnecessary work.

Send to review
only partial numeric runs are present, such as 5 to 9 digits
a 10-digit candidate exists but does not start with 3
multiple valid-looking candidates exist
malformed 92 or +92 pattern appears
normalized output becomes 00000000000
7. Special phone validity rules

Use these as final phone checks:

03000067439 = valid
00000000000 = invalid
do not reject a number because it looks unusual
reject only by explicit structural rules
8. Issue_Date rule

Treat Issue_Date as a strict validation anchor.

For each row:

extract raw Issue_Date from its column zone
parse only if it matches the visible report datetime pattern
store both raw and parsed versions
if parsing fails, flag it
do not infer or repair dates by guessing

The sample PDFs do show a stable Issue_Date pattern, so this is a strong field for row validation.

9. Output dataset design

Store one record per extracted row. Do not deduplicate in extraction.

Minimum fields:

source_file
page_no
row_no
raw_row_text
issue_date_raw
issue_date_parsed
issue_date_status
phone_raw_candidate
phone_normalized
phone_status
candidate_count
parse_zone (contact_column or boundary_zone)
parse_method
review_flag

This preserves exactly what you need later for:

total appearances
unique booking events
behavior over time
10. Phone status values

Keep statuses simple and operational:

valid_11_local
valid_10_missing_zero_normalized
valid_12_92_normalized
valid_13_plus92_normalized
empty_phone
review_partial_digits
review_multiple_candidates
review_conflicting_candidates
review_malformed_candidate
invalid_all_zero
11. Validation process

This should be strong but not overcomplicated.

Row-level validation

For every row:

Issue_Date either parses cleanly or is flagged
phone is either normalized into one accepted structure, marked empty, or flagged for review
no guessing is allowed
File-level validation

For every PDF, compute:

total rows detected
total rows extracted
valid phone count
empty phone count
review count
invalid count

Auto-flag a file only if:

row detection looks abnormal
review rate is unusually high
invalid rate is unusually high
Human QA

Review:

100% of flagged rows
plus a small random sample of accepted rows from each batch

That is enough control to catch systematic errors without creating a heavy manual burden.

12. Duplicate policy

Do not remove duplicates during extraction.

Extraction output must preserve every row-level occurrence. The samples clearly show repeated phone numbers across many rows, so deduplicating now would destroy later business value.

Later analysis should compute separately:

Total appearances = count of all extracted rows per normalized phone
Unique booking events = later event logic, not raw phone dedup
Behavior pattern = time-based analysis using Issue_Date
13. Fallback rule

Use fallback only when necessary.

primary: digital coordinate extraction
secondary: same-row boundary search
third: OCR only for pages where digital text extraction is clearly broken
fourth: AI only for exception assistance, never as the main extractor

AI should never overwrite a deterministic result automatically.

14. Final operating rule

The final production rule is:

Extract row by row from fixed PDF zones, search phones first in the Contact No area and then in the same-row boundary area, prioritize 03 then 3 then 92 then +92, normalize only by explicit Pakistan-number rules, treat truly blank rows as empty instead of review, never deduplicate during extraction, and review only partial, malformed, conflicting, or all-zero cases.

One honest note: no plan can guarantee literal zero error across