# WADF202 - Lab 3: Data Carving & File Recovery Techniques

## Lab Overview
This practical forensic investigation focuses on raw file-system analysis, hexadecimal file signature verification (JPEG SOI/EOI), reverse-hexdump binary reconstruction, data-unit inspection using The Sleuth Kit (TSK), embedded signature scanning via Binwalk, and deleted file carving using Scalpel on a USB forensic image.

## Tools & Environment
* **OS:** Kali Linux
* **Hex & String Analysis:** `xxd`, `strings`
* **File-System & Data-Unit Forensics:** The Sleuth Kit (`img_stat`, `mmls`, `fsstat`, `fls`, `icat`, `blkcat`)
* **Embedded File Discovery:** `binwalk`
* **File Carving:** `scalpel`
* **Integrity Verification:** `md5sum`, `sha256sum`

## Repository Contents
* `WADF202_Lab2_Forensic_Report.pdf` — Complete forensic report with methodology, command logs, screenshots, findings, and limitations.
* `WADF202_Lab2_Evidence.zip` — Supporting evidence archive containing hash logs, `my_scalpel.conf`, `audit.txt`, reconstructed binary artifacts, and carved JPEG files.
* `initial_hashes.md5` / `initial_hashes.sha256` — Cryptographic baseline hashes of original evidence files.
* `my_scalpel.conf` — Custom Scalpel configuration enabling JPEG signature carving.
* `audit.txt` — Scalpel carving execution audit log.

