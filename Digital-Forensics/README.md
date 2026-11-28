# Digital Forensics Portfolio

<p align="center">
  <strong>Practical Digital Forensics & Evidence Examination</strong><br>
  Evidence acquisition · Integrity verification · Examination · Documentation
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Digital%20Forensics-176B87?style=for-the-badge" alt="Digital Forensics">
  <img src="https://img.shields.io/badge/Focus-DFIR-287A55?style=for-the-badge" alt="DFIR">
  <img src="https://img.shields.io/badge/Approach-Evidence--Based-6B5B95?style=for-the-badge" alt="Evidence based approach">
</p>

This section brings together my hands-on digital forensics exercises and project documentation. It records the tools, procedures, evidence-handling considerations, observations, and limitations associated with each practical.

**Portfolio principle:** documentation reflects work that has actually been performed and verified. Planned or incomplete activities are labelled accordingly; findings are not assumed or invented.

## Project directory

| Project | Practical focus | Current status |
|---|---|---|
| [USB Forensic Acquisition](./USB-Forensic-Acquisition/README.md) | Physical USB acquisition with FTK Imager, E01 image creation, and MD5/SHA-1 verification | **Completed** |
| [Autopsy Forensics](./Autopsy-Forensics/README.md) | Examination workflow for an acquired USB image: file-system review, deleted-file entries, keyword search, artifacts, timeline, and reporting | **In progress — findings require verification** |
| [File Imaging and Hash Verification](./File-Imaging-and-Hash-Verification/README.md) | File-level copy with `dd` and MD5/SHA-256 comparison | **Existing practical — documented** |
| [File System Forensics](./File-System-Forensics/README.md) | File-system examination using The Sleuth Kit | **Incomplete documentation** |
| [File Integrity Verification](./File-Integrity-Verification/README.md) | Demonstration of hash changes after file modification | **Existing practical — documented** |
| [Windows Registry Forensics](./Windows-Registry-Forensics/README.md) | Windows Registry artifact examination | **Planned** |
| [Browser Forensics](./Browser-Forensics/README.md) | Browser artifact examination | **Planned** |
| [Network Forensics](./Network-Forensics/README.md) | Network traffic and related forensic artifacts | **Planned** |

## Investigation workflow

The practicals are organized around a common evidence-handling lifecycle:

1. **Preparation and identification** — define the task and document the evidence source.
2. **Acquisition** — create an appropriate forensic copy using a documented method.
3. **Integrity verification** — record and compare cryptographic hashes where applicable.
4. **Examination** — inspect the acquired data with suitable forensic tools.
5. **Analysis** — assess relevant artifacts and observations within the scope of the exercise.
6. **Reporting** — document methods, results, limitations, and supporting screenshots.

Not every project covers every stage. Each README defines the actual scope of that particular exercise.

## Tools represented in this portfolio

| Tool / utility | Use documented in the projects |
|---|---|
| Exterro FTK Imager | Physical USB acquisition and forensic image verification |
| Autopsy | Forensic image examination workflow |
| `dd` | File-level byte-copy exercise |
| `md5sum`, `sha256sum` | File hash calculation and comparison |
| Windows PowerShell 5.1 | USB device identification |
| The Sleuth Kit | Planned / incomplete file-system practical |

Tool names in this table describe their role in the linked exercises; they should not be read as a claim that every listed practical is complete.

## Evidence handling and publication standards

- Use evidence that is owned by you or explicitly authorized for examination.
- Preserve original evidence and conduct examination on verified working copies.
- Record the actual tool versions, commands, timestamps, settings, and outputs used.
- Distinguish observed facts from interpretation and assumptions.
- Document unsuccessful searches, unavailable artifacts, and other limitations.
- Do not claim recovery, tampering, attribution, or user activity without supporting evidence.
- Do not publish original forensic images, private case databases, device serial numbers, personal data, credentials, or unredacted reports.
- Keep sensitive evidence and working case files outside this public repository.

## Project status definitions

- **Completed:** the stated practical activity has been performed and its documented results have been checked.
- **In progress:** work or verification remains before the practical can be considered complete.
- **Existing practical — documented:** a practical and its available records are documented, but the label does not imply a broader forensic investigation.
- **Incomplete documentation:** the available material is not yet sufficient for a reproducible practical.
- **Planned:** the practical has not yet been documented as performed.

## About

**Syed Ijaz Hussain**  
BS Cyber Security · Digital Forensics · DFIR · Cybercrime Investigation

[GitHub Profile](https://github.com/Syed-Ijaz-Hussain) · [Main Portfolio](../../)

---

<p align="center">
  <sub>Learning through practical examination, careful evidence handling, reproducible methods, and honest technical documentation.</sub>
</p>
