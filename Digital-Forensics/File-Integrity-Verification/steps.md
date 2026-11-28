# Lab 03 — Quick Reproduction Steps

Run these commands from the `Lab-03-File-Integrity-Hashing` directory.

```bash
mkdir -p working
printf 'This is a forensic test file\n' > working/evidence-original.txt
cp working/evidence-original.txt working/evidence-modified.txt
printf 'ADDING NEW DATA\n' >> working/evidence-modified.txt

md5sum working/evidence-original.txt working/evidence-modified.txt
sha256sum working/evidence-original.txt working/evidence-modified.txt
```

Expected results:

- Original MD5: `b7793b115efed52dab4207b43c049f97`
- Modified MD5: `d6e7243ebc2f36c57d8298033fd5eb5d`
- Original SHA-256: `335aaf2752deb85043fb515241e94311f455c5cf5a522f7dd57faf69765f409c`
- Modified SHA-256: `97ec020cae4e614d3fd5d07d1dfc173b6e02e94180f4d6e360210c3fd47bc2b0`

The expected values assume the exact text and Unix line endings shown above. If your environment creates different line endings, the hashes will differ.
