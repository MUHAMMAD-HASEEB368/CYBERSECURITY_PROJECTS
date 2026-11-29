# ICDFA WADF202 Lab 1: Autopsy and Sleuth Kit Analysis

Deleted-file recovery and integrity verification of a FAT12 forensic image using Autopsy and The Sleuth Kit.

| | |
|---|---|
| **Case ID** | ICDFA-WADF202-CH01 |
| **Examiner** | Muhammad Haseeb |
| **Student ID** | C11//26//FCDF//17143 |
| **Platform** | Kali Linux |
| **Tools** | Autopsy, img_stat, mmls, fsstat, fls, istat, icat, blkcat, tsk_recover, md5sum, sha256sum, LibreOffice Calc |
| **Report** | [`report/WADF202_Lab1_Autopsy_SleuthKit_Report.pdf`](report/WADF202_Lab1_Autopsy_SleuthKit_Report.pdf) |

> The original evidence image (`Ch01InChap01.dd`) is **not** included in this repository. It is excluded via `.gitignore`.

## Evidence

| Attribute | Value |
|---|---|
| Filename | `Ch01InChap01.dd` |
| Size | 1,474,560 bytes (2,880 sectors x 512) |
| File system | FAT12 (no partition table; file system starts at sector 0) |
| MD5 | `a117773bcf1fc88ec0ab8e0a349fbbcb` |
| SHA-256 | `3ce8053e4f3d9c8ab98b3aadb2480685efb8e4980d34297b83bd5a09b1a7b122` |
| Integrity | SHA-256 identical before and after analysis |

## Key Findings

**Deleted files** (identical in Autopsy and `fls -r -d`):

| File | Metadata address | Size (bytes) |
|---|---|---|
| Billing Letter.doc | 8 | 24,064 |
| confirmation.txt | 11 | 227 |
| letter1.txt | 15 | 121 |
| Regrets.doc | 17 | 23,552 |

**INCOME.XLS**

| Attribute | Value |
|---|---|
| Status | Allocated (not deleted) |
| Metadata address | 13 |
| Size | 13,824 bytes |
| Data units | Sectors 285-311 (27 contiguous sectors) |
| MD5 | `6a2e65afc5af4fc5f9da2859df134eac` |
| SHA-256 | `8d7cd7204d3dae161a8fa879e184865b3bc4a57a4e688abd522a9ff03f62252d` |

Four recovered copies (Autopsy export, `icat`, `blkcat`, `tsk_recover`) are bit-for-bit identical. The recovered workbook opens in LibreOffice Calc ("January Cash Flow", grand total $3,945.00).

## Repository Structure

```
.
├── README.md
├── .gitignore
├── report/               Final PDF report
├── screenshots/          Screenshot evidence
├── working/              Command outputs (hashes, img_stat, fsstat, fls, istat, comparisons)
├── tsk_recovered/        Files recovered with icat, blkcat, tsk_recover
├── autopsy_extracted/    File exported from Autopsy
└── reports/              Autopsy report
```

## Reproduce

```bash
cd ~/ICDFA/WADF202
chmod 444 Ch01InChap01.dd
md5sum Ch01InChap01.dd
sha256sum Ch01InChap01.dd

img_stat Ch01InChap01.dd
mmls Ch01InChap01.dd
fsstat Ch01InChap01.dd
fls Ch01InChap01.dd
fls -r -d Ch01InChap01.dd
fls -r -p Ch01InChap01.dd | grep -i "INCOME.XLS"
istat Ch01InChap01.dd 13

icat Ch01InChap01.dd 13 > tsk_recovered/INCOME_icat.xls
blkcat Ch01InChap01.dd 285 27 > tsk_recovered/INCOME_blkcat_raw.xls
tsk_recover -a Ch01InChap01.dd tsk_recovered/bulk_deleted/

md5sum autopsy_extracted/* tsk_recovered/*.xls tsk_recovered/bulk_deleted/*Income*
sha256sum autopsy_extracted/* tsk_recovered/*.xls tsk_recovered/bulk_deleted/*Income*

sha256sum Ch01InChap01.dd   # must equal the initial SHA-256 above
```

## Notes

- `mmls` returns no output because the image is a bare FAT12 volume without a partition table.
- `tsk_recover -a` recovers allocated files only (here: `Income.xls` and `Client Info.mdb`).
- Errors encountered and their corrections are documented in Part G of the PDF report.
- Only the authorised ICDFA training image was used. The original image was never modified.
