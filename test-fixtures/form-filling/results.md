# Isi Borang PDF: synthetic fixture results

Tested against the published `v3.0-alfa20.0.1` page in Chromium at 390x844. Each fixture is a single-page PDF with no AcroForm fields. The detector therefore uses the rendered appearance. Every label and value is invented; the ID-like sample is explicitly fake. One detection pass was run per fixture.

| Fixture | Expected blank targets | Detected | Result |
|---|---|---:|---|
| `01-line-fields.pdf` | 5 ruled lines | 6 | All 5 lines found; one tiny false positive over title text. |
| `02-dotted-labels.pdf` | 5 dotted lines | 8 | All 5 lines found; 3 tiny false positives over title text. Entered `SAMPLE` on the first line and saved; rendered output stayed on the dotted baseline. |
| `03-fake-id-boxes.pdf` | 25 digit boxes (12 + 8 + 5) | 27 | All boxes were detected; 2 small false positives on printed text. Some boxes inherited labels from nearby title/sample text instead of the field label. |
| `04-checkboxes.pdf` | 6 empty check boxes | 7 | All 6 check boxes found; one false positive on the instruction text. The two final boxes received the same `Reject` label. |
| `05-table-cells.pdf` | 8 blank cells (Qty and Notes across 4 rows) | 15 | All 8 blank cells found. It also marked the 3 header cells and 4 numbered Item cells as fillable. |
| `06-two-columns.pdf` | 6 ruled fields | 7 | All 6 fields found; one tiny false positive on the title. |
| `07-rotated-page.pdf` | 3 ruled fields on a 90-degree rotated page | 3 | None of the 3 lines were found. The 3 detections are tiny boxes on rotated printed text. High severity. |
| `08-tilted-scan.pdf` | 4 ruled fields | 7 | All 4 lines found; 3 tiny false positives on title/footer text. |
| `09-shaded-scan.pdf` | 4 ruled fields | 8 | All 4 lines found; 4 small false positives over title/label text. |
| `10-mixed-layout.pdf` | 13 targets: 2 lines, 3 check boxes, 6 blank table cells, 2 comment lines | 15 | Both comment lines were missed. It marked 3 table header cells and one title fragment as extra targets; the other 11 expected targets were found. High severity. |

## Summary

- The detector found ordinary lines, dotted lines, digit boxes, check boxes, table blanks, two-column fields, and the lines on synthetic tilted/shaded scans in this one pass.
- Rotated pages are a clear failure: every expected line was missed.
- Printed text in titles, instructions, table headers, and numbered cells caused false positives. Labels on character boxes can also be assigned from nearby text.
- A sample string typed into a dotted field remained inside the line in the editor and in the saved PDF render.
- During this sequence, the previous saved-output card remained visible after choosing a different input PDF. This may be intended session history, but can look stale beside the new file.

No real documents or personal data were used. Repeated runs, other browsers, and physical devices were not covered.
