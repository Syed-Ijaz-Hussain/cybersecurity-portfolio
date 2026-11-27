# Digital Forensics Labs

This directory contains practical exercises completed as part of my BS Cyber Security learning. Each lab is documented with its objective, evidence or sample data, procedure, commands, and verification results where those materials are available.

> **Important:** These are controlled learning exercises using sample data. They are not descriptions of a real criminal investigation, and they do not establish forensic readiness for court use.

## Lab catalogue

| Lab | Topic | Current materials |
|---|---|---|
| [Lab 01 — File Imaging and Hash Verification](./Lab-01-Disk-Imaging-using-dd/README.md) | Create a byte-for-byte copy of a sample evidence file with `dd`, then compare MD5 and SHA-256 hashes. | Sample file, image copy, hash records, report PDF |
| [Lab 02 — File System Analysis with The Sleuth Kit](./Lab-02-File%20System%20Analysis%20using%20The%20Sleuth%20Kit/README.md) | File-system examination using The Sleuth Kit. | Lab documentation is not yet complete; dataset and verified commands/results need to be added. |
| [Lab 03 — File Integrity Hashing](./Lab-03-File-Integrity-Hashing/README.md) | Demonstrate how file modification changes cryptographic hashes. | Sample evidence, original/modified hash records, screenshots, report PDF |

## Reproducibility standard

Each completed lab should record:

1. **Environment:** operating system, tool name, and tool version.
2. **Evidence:** source filename, file size, and SHA-256 hash.
3. **Procedure:** commands in the order they were executed.
4. **Results:** actual command output and interpretation.
5. **Integrity:** hashes before and after any operation that could affect evidence.
6. **Limitations:** what the exercise demonstrates and what it does not demonstrate.

## Safety and evidence handling

- Use only the supplied sample data or evidence you are authorized to examine.
- Never run experiments on an original device or original evidence.
- Keep an untouched source copy and perform exercises on a working copy.
- Do not publish private, personal, or case-sensitive evidence.

## Author

Syed Ijaz Hussain  
BS Cyber Security — Riphah International University, Lahore
