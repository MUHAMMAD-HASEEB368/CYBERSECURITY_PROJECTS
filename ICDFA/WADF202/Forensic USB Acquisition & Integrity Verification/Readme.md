# CIP-B102-Lab4: Forensic USB Acquisition & Integrity Verification

**Program:** Fellowship in Cybersecurity and Digital Forensics (FCDF) — ICDFA  
**Module:** Module 3 — Forensic Disk Imaging & Evidence Preservation  
**Lab ID:** CIP-B102-Lab4  
**Trainee Name:** Muhammad Haseeb  
 **Date Completed:** December 2026  

---

## 1. Lab Overview & Background

This repository contains the complete documentation, acquisition logs, verification screenshots, and final PDF report for **CIP-B102-Lab4**. Acting in the role of a junior digital forensic trainee, the objective of this practical is to acquire a forensically sound, bit-for-bit raw image of a controlled USB storage device, verify cryptographic integrity using dual hashing algorithms, and validate the presence of target evidence files without altering the original media.

> **Acquisition Context:** Building upon the controlled evidence-handling, Linux forensic workflows, and cryptographic verification methodologies established in earlier modules of this fellowship, this procedure was executed and documented on a dedicated acquisition workstation to ensure repeatable, court-admissible forensic standards.

---

## 2. Objectives Demonstrated

* Explain the purpose and forensic necessity of bit-stream disk imaging over logical file copying.
* Prepare controlled test evidence (`CIP-B102-Lab4-Evidence/firstname_lastname.txt`) on an isolated storage device.
* Identify target block devices accurately to prevent accidental data destruction.
* Acquire a raw forensic image (`.dd`) using approved low-level imaging tools (**FTK Imager** / Linux **`dd`**).
* Compute and compare **MD5** and **SHA-256** cryptographic hashes across the source device and acquired image.
* Validate acquired image contents via read-only mounting / forensic inspection.
* Analyze operational risks associated with low-level block imaging utilities.

---

## 3. Evidence & Acquisition Metadata

| Parameter | Recorded Value |
| :--- | :--- |
| **Case / Lab ID** | `CIP-B102-Lab4` |
| **Examiner / Student** | Muhammad Haseeb |
| **Source Media Description** | `[e.g., SanDisk Cruzer Blade USB / Controlled Test USB]` |
| **Media Capacity** | `[e.g., 16 GB / 500 MB]` |
| **Target Evidence Folder** | `CIP-B102-Lab4-Evidence` |
| **Target Evidence File** | `muhammad_haseeb.txt` |
| **Acquisition Method** | Physical / Raw Bit-Stream Imaging (`DD`) |
| **Acquisition Tool & Version** | `[e.g., GNU dd (coreutils) / AccessData FTK Imager v4.7.1]` |
| **Acquired Image Filename** | `CIPB102_Lab4_Muhammad_Haseeb_USB.dd` |
| **Hash Algorithms Used** | MD5 & SHA-256 |

---

## 4. Cryptographic Hash Verification

To prove bit-for-bit fidelity and confirm zero alteration during acquisition, cryptographic digests were generated independently for both the source USB device and the resulting `.dd` forensic image:

| Algorithm | Source Device Hash | Acquired Image (`.dd`) Hash | Verification Status |
| :--- | :--- | :--- | :--- |
| **MD5** | `[Paste Source MD5 Hash]` | `[Paste Image MD5 Hash]` | **MATCH** |
| **SHA-256** | `[Paste Source SHA-256 Hash]` | `[Paste Image SHA-256 Hash]` | **MATCH** |

---

## 5. Key Commands Executed (Linux Workflow)

```bash
# 1. Identify attached block devices accurately
lsblk

# 2. Unmount active USB partition prior to imaging
sudo umount /dev/sdX1

# 3. Acquire bit-stream raw forensic image
sudo dd if=/dev/sdX of=~/CIP-B102-Lab4/CIPB102_Lab4_Muhammad_Haseeb_USB.dd bs=4M status=progress conv=noerror,sync

# 4. Calculate MD5 and SHA-256 hashes for source and image
sudo md5sum /dev/sdX ~/CIP-B102-Lab4/CIPB102_Lab4_Muhammad_Haseeb_USB.dd
sudo sha256sum /dev/sdX ~/CIP-B102-Lab4/CIPB102_Lab4_Muhammad_Haseeb_USB.dd

# 5. Validate acquired image via read-only loopback mount
sudo mkdir -p /mnt/usb_verify
sudo mount -o ro,loop ~/CIP-B102-Lab4/CIPB102_Lab4_Muhammad_Haseeb_USB.dd /mnt/usb_verify
cat /mnt/usb_verify/CIP-B102-Lab4-Evidence/muhammad_haseeb.txt
sudo umount /mnt/usb_verify
