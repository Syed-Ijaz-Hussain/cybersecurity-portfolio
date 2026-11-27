# Lab 03 — File Integrity Verification with MD5 and SHA-256

## 1. Objective

Demonstrate how changing the contents of a file changes its cryptographic hash. The lab compares a sample file before and after modification using MD5 and SHA-256.

## 2. Tools

- Linux terminal
- `md5sum`
- `sha256sum`

Record the actual operating system and tool versions used when repeating the exercise:

```bash
cat /etc/os-release
md5sum --version | head -n 1
sha256sum --version | head -n 1
```

## 3. Sample evidence

The original sample content recorded in the lab is:

```text
This is a forensic test file
```

The current committed file at `evidence/evidence.txt` contains an additional line:

```text
This is a forensic test file
ADDING NEW DATA
```

The current file therefore represents the modified state.

## 4. Reproduce the experiment

Run from this lab directory. Create a fresh working copy of the original sample:

```bash
mkdir -p working
printf 'This is a forensic test file\n' > working/evidence-original.txt
cp working/evidence-original.txt working/evidence-modified.txt
printf 'ADDING NEW DATA\n' >> working/evidence-modified.txt
```

Calculate both hashes:

```bash
md5sum working/evidence-original.txt working/evidence-modified.txt
sha256sum working/evidence-original.txt working/evidence-modified.txt
```

## 5. Recorded results

The original and modified hash values recorded in this repository are:

| State | MD5 | SHA-256 |
|---|---|---|
| Original | `b7793b115efed52dab4207b43c049f97` | `335aaf2752deb85043fb515241e94311f455c5cf5a522f7dd57faf69765f409c` |
| Modified | `d6e7243ebc2f36c57d8298033fd5eb5d` | `97ec020cae4e614d3fd5d07d1dfc173b6e02e94180f4d6e360210c3fd47bc2b0` |

The recorded modified hashes match the bytes in the currently committed `evidence/evidence.txt` file.

## 6. Interpretation

The original and modified files produce different MD5 and SHA-256 values. This demonstrates that the file's content changed and that the hash can be used to detect a difference between two file states.

A hash comparison does not explain what caused the change or who made it. Preserve the original file and record the context of any examination separately.

## 7. Reproducibility and evidence

- Run the commands yourself in a clean working directory.
- Keep the original sample unchanged.
- Save the terminal output and genuine screenshots.
- Record the date, operating system, and tool versions.
- Compare your output with the recorded values above.

## 8. Limitations

This is a basic file-integrity demonstration. It is not a complete forensic acquisition, chain-of-custody process, or proof of authenticity of evidence from a real case.

## 9. Lab materials

- [Current modified evidence file](./evidence/evidence.txt)
- [Recorded original and modified hashes](./original_hashes.txt)
- [Screenshots](./screenshots/)
- [Lab report PDF](./Lab_Document/Lab3_File_Integrity_Verification.pdf)
