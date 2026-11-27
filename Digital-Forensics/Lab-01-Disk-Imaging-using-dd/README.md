# Lab 01 — Sample Evidence File Imaging with `dd`

## 1. Objective

Create a byte-for-byte copy of a supplied sample evidence file using the Linux `dd` utility, then compare the MD5 and SHA-256 hashes of the source file and the copy.

**Scope clarification:** The committed source artifact is a small text file. This exercise demonstrates file-level copying and integrity verification. It is **not** a physical disk acquisition or a full-device forensic imaging exercise.

## 2. Lab environment

Record the environment you actually use before running the commands:

| Item | Value |
|---|---|
| Operating system | Kali Linux (as described in the original lab notes; verify your installed release) |
| Imaging utility | `dd` |
| Hash utilities | `md5sum`, `sha256sum` |
| Source evidence | `Evidence/evidence.txt` |
| Existing copy | `Evidence/evidence.img` |

Record exact versions with:

```bash
cat /etc/os-release
dd --version | head -n 1
md5sum --version | head -n 1
sha256sum --version | head -n 1
```

## 3. Evidence provided

The repository contains:

- `Evidence/evidence.txt` — sample source text file.
- `Evidence/evidence.img` — a copy containing the same bytes.

The current source file is 32 bytes and ends with a carriage-return/line-feed pair. Treat the committed file as the lab input; do not edit it during the exercise.

## 4. Reproduce the copy

Run these commands from this lab directory:

```bash
mkdir -p working-output
dd if=Evidence/evidence.txt of=working-output/evidence-copy.img bs=4M status=progress
```

Compare file sizes:

```bash
wc -c Evidence/evidence.txt working-output/evidence-copy.img
```

Both files should report the same size.

## 5. Verify integrity

Calculate the source and copy hashes:

```bash
md5sum Evidence/evidence.txt working-output/evidence-copy.img
sha256sum Evidence/evidence.txt working-output/evidence-copy.img
```

For this committed sample, the expected values are:

| Algorithm | Expected hash for both files |
|---|---|
| MD5 | `2b971713f74880ea34013b52bd78827e` |
| SHA-256 | `783bf498ad673c7eb43c47020c9b33f1f4fd22f56447d37a2ec873050d706faf` |

The source and copy must produce identical values for each algorithm. SHA-256 is the preferred integrity value for this exercise; MD5 is retained only because it appears in the original lab records.

You can also ask the shell to compare the files byte-for-byte:

```bash
cmp --silent Evidence/evidence.txt working-output/evidence-copy.img && echo "MATCH: files are identical" || echo "MISMATCH: files differ"
```

## 6. Existing repository records

The `Hash/` directory contains hash records from an earlier run. Those recorded values did not match the currently committed 32-byte sample file, so the records have been recalculated for the current repository evidence. The values above are the expected hashes for the committed source file.

## 7. Interpretation

If the source and copy have the same file size and matching cryptographic hashes, this supports the conclusion that the copy is byte-for-byte identical to the source at the time of comparison.

A matching hash does not, by itself, prove who collected the evidence, when it was collected, or that the original device was write-protected. Those matters require separate documentation and controls.

## 8. Limitations

- This is a sample **file-copy** exercise, not a full disk acquisition.
- No hardware write blocker or physical storage device is demonstrated here.
- The exercise does not establish a complete chain of custody.
- MD5 is included for comparison with the original coursework record; use SHA-256 for the primary integrity record.

## 9. Suggested evidence to add after rerunning

Add your genuine terminal screenshots and a short run log showing the environment, commands, output, and date of execution. Do not add screenshots or results that were not produced by an actual run.

## 10. Related files

- [Sample evidence](./Evidence/evidence.txt)
- [Committed image copy](./Evidence/evidence.img)
- [MD5 record](./Hash/md5_hash.txt)
- [SHA-256 record](./Hash/sha256_hash.txt)
- [Original lab report PDF](./Report/Disk-Imaging-Forensic-Lab-Report.pdf.pdf)
