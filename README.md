# Delhi NCR MBA Colleges Research Report (2025–2026)

Comprehensive research, fee structures, latest placement data (`2024–26` / `2023–25`), ROI calculations, visual benchmarks, and head-to-head comparisons covering **29 MBA/PGDM programs** across Delhi NCR.

## Folder Structure

```text
delhi-ncr-mba-report/
├── index.html                                         # Interactive offline HTML dashboard (charts, filters, compare tool)
├── Delhi_NCR_MBA_Colleges_Comparison_2025_2026.docx   # Final formatted Word report (8 pages, A4 Landscape)
├── README.md                                          # Project guide & regeneration instructions
├── report/
│   └── delhi_ncr_mba_comparison.md                    # Full Markdown research report
├── charts/
│   ├── chart1_fees_vs_ctc.png                         # Top 12 Fees vs Average CTC chart
│   ├── chart2_roi_leaderboard.png                     # Top 10 Tuition ROI Multiple leaderboard
│   └── chart3_value_matrix.png                        # Strategic Value Matrix (all 29/30 programs)
└── scripts/
    └── generate_docx.py                               # Python script to rebuild charts & .docx
```

## Regenerating the Word Report

Requires Python 3 with `matplotlib` and `numpy` (uses Python stdlib `zipfile` + OpenXML — no `python-docx` needed):

```powershell
python scripts/generate_docx.py
```

## Notes
- Placement data reflects latest reported final cycles (`2024–26` where published, `2023–25` otherwise).
- Always verify exact `2026–28` / `2027–29` offer-letter fee annexures (hostel, mess, security deposits, and international immersion fees) before finalizing admission.
