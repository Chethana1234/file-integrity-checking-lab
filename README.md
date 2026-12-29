# Lab 3: Integrity Checking Tools

Using `md5sum` and `sha1sum` on Kali Linux to detect changes to a file.

## Steps

1. Create a test file: `nano Lab1`
2. Save its hashes: `sha1sum * > Hash1` and `md5sum * > Hash3`
3. Verify the files: `sha1sum -c Hash1` and `md5sum -c Hash3` (result: OK)
4. Edit the file: `nano Lab1`
5. Verify again (result: **FAILED** for `Lab1`)

## Screenshots

### Creating hashes
![Creating hashes](images/hashing.png)

### Detecting the change
![Verification results](images/verification.png)

## What I learned

- Changing a file changes its hash, so verification fails.
- Check a hash file with the same algorithm that created it. `md5sum -c Hash1` gave an error because `Hash1` held SHA-1 hashes.
- `>` overwrites a file, so use a new name to keep earlier hashes.
- MD5 and SHA-1 are broken against deliberate collisions. Use SHA-256 (`sha256sum`) where security matters.

[Full lab PDF](Lab3_Integrity_Checking.pdf)
