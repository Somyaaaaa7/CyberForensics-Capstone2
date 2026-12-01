# Case Eclipse: Digital Evidence Recovery from a Tampered Laptop and Damaged SIM Card

**Author:** Somya Sharma  
**Unit:** Unit 4 — Forensic Tools and Processing of Electronic Evidence (Capstone Project 2)  
**Final Forensic Report:** `Case_Eclipse_Forensic_Report_SomyaSharma.pdf`

## Executive Findings Summary
1. **Disk Imaging & Slack Space Recovery:** Acquired a 40 MB FAT32 forensic disk image (`evidence/laptop_suspect.dmg`) verified via SHA-256 hashing. Slack-space extraction (`icat -s`) on `readme.txt` recovered an overwritten credential token (`E_ROOT_TOKEN=8821-ZETA-9904`) and C2 exfiltration IP (`185.220.101.44`).
2. **Damaged SIM Card Extraction:** Carved 6 intact records (`EF_ADN` contacts, `EF_SMS` deleted/active messages, and `EF_LND` call logs) from `evidence/damaged_sim.bin`, linking handler `+919811044219` to the suspect's exfiltration upload and intentional SIM damage.
3. **Deleted, Compressed & Masqueraded File Recovery:** Recovered deleted `wire_manifest.txt` and `backup_keys.zip` (`ssh_id_rsa.key`), and detected anti-forensic timestomping (`2019-01-01`) and extension spoofing (`vacation_photo.jpg` containing `0x504B0304` PK ZIP magic bytes).

## Repository Structure
- `Case_Eclipse_Forensic_Report_KrishAgarwal.pdf` — Complete forensic expert report with tool comparison, metadata tables, anti-forensics analysis, and legal considerations
- `evidence/` — Simulated forensic disk image (`laptop_suspect.dmg`) and damaged SIM binary dump (`damaged_sim.bin`)
- `recovered_files/` — Carved deleted files (`recovered_wire_manifest.txt`, `recovered_backup_keys.zip`) and extracted slack strings (`slack_extracted.txt`)
- `metadata/` — Evidence chain-of-custody ledger (`evidence_ledger.csv`) and SIM records (`sim_recovered_entries.csv`)
- `logs/` — Pre/post-acquisition SHA-256 digests (`acquisition_hashes.log`) and Sleuth Kit file-system tree (`fls_tree.log`)
- `screenshots/` — Visual verification of imaging, slack hex dump, deleted file recovery, and SIM parsing
- `.github/workflows/forensic-ci.yml` — GitHub Actions CI pipeline validating folder structure and Markdown linting

## Setup & Reproduction Instructions
1. Install The Sleuth Kit (`brew install sleuthkit` on macOS or `apt install sleuthkit` on Linux) and Python 3.
2. Verify evidence hashes against `logs/acquisition_hashes.log` using `shasum -a 256 evidence/*`.
3. Inspect partition offsets with `mmls evidence/laptop_suspect.dmg` and extract slack space via `icat -o 1 -s evidence/laptop_suspect.dmg <INODE>`.

## Authorship Declaration
I declare that this forensic investigation, data recovery workflow, evidence metadata ledger, and expert report are my original work prepared for Unit 4 Capstone Project 2.
