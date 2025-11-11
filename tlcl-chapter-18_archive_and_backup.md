# Chapter 18: Archiving and Backup - Lab Materials

## Overview
This chapter covers essential tools for managing collections of files, including compression, archiving, and synchronization. These skills are fundamental for system administration, data management, and backup strategies.

## Key Commands Covered
- `gzip` / `gunzip` - Compress or expand files
- `bzip2` / `bunzip2` - Block sorting file compressor
- `tar` - Tape archiving utility
- `zip` / `unzip` - Package and compress files
- `rsync` - Remote file and directory synchronization

---

## Section 1: File Compression Fundamentals

### Understanding Data Compression

**Compression Concept:**
Data compression removes redundancy from data to reduce storage space and transmission time.

**Example: Run-length encoding**
- Uncompressed: 100 x 100 pixel black image = 30,000 bytes
- Compressed: Store "10,000 black pixels" = much smaller

### Compression Types

#### Lossless Compression
- Preserves all original data
- Restored file is identical to original
- Used for: documents, programs, archives
- Examples: gzip, bzip2, zip

#### Lossy Compression
- Removes some data to achieve higher compression
- Restored file is close approximation, not identical
- Used for: images, audio, video
- Examples: JPEG (images), MP3 (audio)

**This chapter focuses on lossless compression only.**

---

## Section 2: The gzip Program

### Basic gzip Usage

The `gzip` program compresses files and replaces the original with a compressed version.

#### Simple Compression Example
```bash
# Create a test file
ls -l /etc > foo.txt
ls -l foo.*
# -rw-r--r-- 1 me me 15738 2025-10-14 07:15 foo.txt

# Compress the file
gzip foo.txt

# View compressed file
ls -l foo.*
# -rw-r--r-- 1 me me 3230 2025-10-14 07:15 foo.txt.gz
# Note: Original replaced, size reduced to ~20%, permissions preserved
```

#### Decompression with gunzip
```bash
# Decompress the file
gunzip foo.txt.gz

# Original file restored
ls -l foo.*
# -rw-r--r-- 1 me me 15738 2025-10-14 07:15 foo.txt
# Permissions and timestamp preserved
```

### gzip Options

#### Testing Compressed Files
```bash
# Compress a file
gzip foo.txt

# Test integrity of compressed file
gzip -tv foo.txt.gz
# foo.txt.gz: OK

# Decompress using -d option
gzip -d foo.txt.gz
```

#### Common gzip Options Table

| Option | Long Option | Description |
|--------|-------------|-------------|
| `-c` | `--stdout`, `--to-stdout` | Write to stdout, keep original files |
| `-d` | `--decompress`, `--uncompress` | Decompress (acts like gunzip) |
| `-f` | `--force` | Force compression even if file exists |
| `-h` | `--help` | Display usage information |
| `-l` | `--list` | List compression statistics |
| `-r` | `--recursive` | Recursively compress files in directories |
| `-t` | `--test` | Test integrity of compressed file |
| `-v` | `--verbose` | Display verbose messages |
| `-1` to `-9` | `--fast` to `--best` | Set compression level (1=fast, 9=best) |

### Advanced gzip Usage

#### Keeping Original Files
```bash
# Compress while keeping original
gzip -c foo.txt > foo.txt.gz

# Original file remains
ls -l foo.*
```

#### Using gzip with Standard I/O
```bash
# Create compressed file from command output
ls -l /etc | gzip > foo.txt.gz

# View compressed file contents
gunzip -c foo.txt.gz | less

# Alternative: use zcat
zcat foo.txt.gz | less

# Even easier: use zless
zless foo.txt.gz
```

#### Compression Levels
```bash
# Fastest compression (least compression)
gzip -1 largefile.txt
# or
gzip --fast largefile.txt

# Maximum compression (slowest)
gzip -9 largefile.txt
# or
gzip --best largefile.txt

# Default compression level is -6
gzip largefile.txt
```

#### Viewing Compression Statistics
```bash
# Compress a file
gzip foo.txt

# View compression statistics
gzip -l foo.txt.gz
#         compressed        uncompressed  ratio uncompressed_name
#               3230               15738  79.5% foo.txt
```

---

## Section 3: The bzip2 Program

### bzip2 Overview

The `bzip2` program uses a different compression algorithm that achieves higher compression ratios but is slower than gzip.

### Basic bzip2 Usage

```bash
# Create test file
ls -l /etc > foo.txt
ls -l foo.txt
# -rw-r--r-- 1 me me 15738 2025-10-17 13:51 foo.txt

# Compress with bzip2
bzip2 foo.txt

# View compressed file (note .bz2 extension)
ls -l foo.txt.bz2
# -rw-r--r-- 1 me me 2792 2025-10-17 13:51 foo.txt.bz2
# Note: Better compression than gzip (~18% vs ~20%)

# Decompress
bunzip2 foo.txt.bz2
```

### bzip2 vs gzip Comparison

```bash
# Compare compression ratios
ls -l /etc > testfile.txt

# Compress with gzip
cp testfile.txt test1.txt
gzip test1.txt
ls -lh test1.txt.gz

# Compress with bzip2
cp testfile.txt test2.txt
bzip2 test2.txt
ls -lh test2.txt.bz2

# bzip2 typically provides 10-15% better compression
# but takes longer to compress
```

### bzip2 Commands

Similar to gzip, bzip2 has companion programs:
- `bunzip2` - Decompress .bz2 files
- `bzcat` - View compressed files (like zcat)
- `bzip2recover` - Recover data from damaged .bz2 files

```bash
# View compressed bzip2 file
bzcat foo.txt.bz2 | less

# Test integrity
bzip2 -tv foo.txt.bz2
```

### When to Use bzip2 vs gzip

**Use gzip when:**
- Speed is important
- You need wide compatibility
- Working with many small files

**Use bzip2 when:**
- Maximum compression is priority
- File size matters more than time
- Archiving large files for long-term storage

---

## Section 4: The tar Program - Archiving

### Understanding tar (Tape Archive)

The `tar` program bundles multiple files and directories into a single archive file, originally designed for tape backup systems.

### tar Modes

tar operates in different modes:
- **Create mode** (`-c`): Create new archive
- **Extract mode** (`-x`): Extract files from archive
- **List mode** (`-t`): List archive contents
- **Append mode** (`-r`): Append files to existing archive

### Creating Archives

#### Basic Archive Creation
```bash
# Create archive of a directory
tar -cf playground.tar playground

# Verify archive was created
ls -lh playground.tar
```

#### Archive with Compression (Recommended)

**Using gzip compression:**
```bash
# Create gzip-compressed tar archive
tar -czf playground.tar.gz playground

# Or use traditional naming
tar -czf playground.tgz playground
```

**Using bzip2 compression:**
```bash
# Create bzip2-compressed tar archive
tar -cjf playground.tar.bz2 playground

# Or use traditional naming
tar -cjf playground.tbz playground
```

#### Verbose Mode
```bash
# Create archive with verbose output
tar -cvf playground.tar playground
# Shows each file being added:
# playground/
# playground/dir-001/
# playground/dir-001/file-A
# ...
```

### Listing Archive Contents

```bash
# List contents without extracting
tar -tf playground.tar

# List with details (verbose)
tar -tvf playground.tar
# drwxr-xr-x me/me         0 2025-10-17 13:00 playground/
# drwxr-xr-x me/me         0 2025-10-17 13:00 playground/dir-001/
# -rw-r--r-- me/me         0 2025-10-17 13:00 playground/dir-001/file-A
# ...

# List compressed archives
tar -tzf playground.tar.gz     # gzip
tar -tjf playground.tar.bz2    # bzip2
```

### Extracting Archives

#### Basic Extraction
```bash
# Extract entire archive
tar -xf playground.tar

# Extract with verbose output
tar -xvf playground.tar
```

#### Extracting Compressed Archives
```bash
# Extract gzip-compressed archive
tar -xzf playground.tar.gz

# Extract bzip2-compressed archive
tar -xjf playground.tar.bz2

# Modern tar auto-detects compression
tar -xf playground.tar.gz    # Works automatically
```

#### Extracting Specific Files
```bash
# Extract only specific files/directories
tar -xf playground.tar playground/dir-001

# Extract multiple specific items
tar -xf playground.tar playground/dir-001 playground/dir-002

# Use wildcards (must quote them)
tar -xf playground.tar --wildcards 'playground/dir-*/file-A'
```

### tar Options Reference

| Option | Description |
|--------|-------------|
| `-c` | Create archive |
| `-x` | Extract archive |
| `-t` | List archive contents |
| `-v` | Verbose output |
| `-f filename` | Specify archive filename (must be last option) |
| `-z` | Compress/decompress with gzip |
| `-j` | Compress/decompress with bzip2 |
| `-p` | Preserve file permissions (default for root) |
| `-P` | Preserve absolute pathnames (don't strip leading /) |
| `-C directory` | Change to directory before operation |
| `--exclude=pattern` | Exclude files matching pattern |

### Advanced tar Usage

#### Extracting to Different Directory
```bash
# Extract to specific location
mkdir /tmp/extracted
tar -xf playground.tar -C /tmp/extracted

# Verify
ls /tmp/extracted
```

#### Creating Archives with Exclusions
```bash
# Exclude specific patterns
tar -czf backup.tar.gz --exclude='*.tmp' --exclude='*.log' ~/project

# Exclude multiple patterns
tar -czf backup.tar.gz \
    --exclude='node_modules' \
    --exclude='.git' \
    --exclude='*.o' \
    ~/project
```

#### Piping tar Through Network
```bash
# Send archive over SSH to remote system
tar -czf - ~/project | ssh user@remote 'tar -xzf - -C /backup'

# Receive archive from remote system
ssh user@remote 'tar -czf - /data' | tar -xzf -
```

---

## Section 5: The zip Program

### zip Overview

The `zip` program is primarily used for compatibility with Windows systems. Unlike tar, zip combines archiving and compression in one step.

### Creating zip Archives

```bash
# Create zip archive recursively
zip -r playground.zip playground

# Result
ls -lh playground.zip
```

### Listing zip Contents

```bash
# List archive contents
unzip -l playground.zip
# Archive:  playground.zip
#   Length      Date    Time    Name
# ---------  ---------- -----   ----
#         0  2025-10-18 14:08   playground/
#         0  2025-10-18 14:08   playground/dir-001/
#         0  2025-10-18 14:08   playground/dir-001/file-A
# ...
```

### Extracting zip Archives

```bash
# Extract to current directory
unzip playground.zip

# Extract to specific directory
unzip playground.zip -d /tmp/extracted

# Test archive integrity
unzip -t playground.zip
```

### Viewing zip File Contents

```bash
# View text file inside archive without extracting
unzip -p ls-etc.zip | less
```

### zip vs tar+gzip

**Use zip when:**
- Exchanging files with Windows users
- Need single-file archive+compression
- Compatibility is priority

**Use tar+gzip when:**
- Working on Unix/Linux systems
- Need better performance
- Want more flexibility with compression options
- Industry standard for Unix backups

---

## Section 6: File Synchronization with rsync

### rsync Overview

The `rsync` program efficiently synchronizes files and directories between locations by copying only the differences.

### Basic rsync Syntax

```bash
rsync [options] source destination
```

**Source/destination can be:**
- Local file or directory
- Remote file: `[user@]host:path`
- rsync server: `rsync://[user@]host[:port]/path`

**Note:** Either source OR destination must be local (no remote-to-remote).

### Basic Local Synchronization

```bash
# Prepare test environment
rm -rf foo/*

# Synchronize playground to foo
rsync -av playground foo

# Output shows files being copied:
# building file list ... done
# playground/
# playground/dir-001/
# playground/dir-001/file-A
# ...
# sent 135759 bytes  received 57870 bytes  387258.00 bytes/sec
# total size is 3230  speedup is 0.02
```

### rsync Efficiency

```bash
# Run rsync again (no changes)
rsync -av playground foo

# Output shows minimal work:
# building file list ... done
# sent 22635 bytes  received 20 bytes  45310.00 bytes/sec
# total size is 3230  speedup is 0.14

# Note: No files listed - rsync detected no changes needed
```

### Detecting and Copying Changes

```bash
# Modify a file
touch playground/dir-099/file-Z

# Run rsync again
rsync -av playground foo

# Output shows only changed file:
# building file list ... done
# playground/dir-099/file-Z
# sent 22685 bytes  received 42 bytes  45454.00 bytes/sec
# total size is 3230  speedup is 0.14
```

### Understanding Trailing Slash Behavior

This is a critical rsync feature!

```bash
# Create test directories
mkdir source destination
touch source/file1

# WITHOUT trailing slash - copies directory itself
rsync source destination
ls destination
# source/    (directory was copied into destination)

# WITH trailing slash - copies only contents
rsync source/ destination
ls destination
# file1      (only contents copied, not directory)
```

**Key Concept:**
- `source` → copies the directory
- `source/` → copies the directory's contents

### Common rsync Options

| Option | Description |
|--------|-------------|
| `-a` | Archive mode (recursive, preserve permissions, times, etc.) |
| `-v` | Verbose output |
| `-r` | Recursive |
| `-p` | Preserve permissions |
| `-t` | Preserve modification times |
| `-g` | Preserve group |
| `-o` | Preserve owner |
| `-l` | Copy symlinks as symlinks |
| `-n` | Dry run (show what would be done) |
| `--delete` | Delete files in destination not in source |
| `--exclude=PATTERN` | Exclude files matching pattern |
| `--progress` | Show progress during transfer |
| `-z` | Compress during transfer |

### Practical Backup Example

```bash
# Create backup directory on external drive
mkdir /media/BigDisk/backup

# Perform system backup
sudo rsync -av --delete /etc /home /usr/local /media/BigDisk/backup

# What this does:
# - Copies /etc, /home, /usr/local to backup
# - Preserves all file attributes (-a)
# - Shows progress (-v)
# - Removes files from backup that no longer exist in source (--delete)
```

### Creating a Backup Alias

```bash
# Add to ~/.bashrc
alias backup='sudo rsync -av --delete /etc /home /usr/local /media/BigDisk/backup'

# Usage: just attach drive and run
backup
```

### Using rsync with Dry Run

```bash
# Test what would be copied without actually copying
rsync -avn --delete /etc /home /media/BigDisk/backup

# The -n (or --dry-run) shows what would happen
# Safe way to test before actual backup
```

---

## Section 7: Network Operations with rsync

### rsync Over SSH

#### Remote Backup Using SSH

```bash
# Backup to remote system using SSH
sudo rsync -av --delete --rsh=ssh /etc /home /usr/local remote-sys:/backup

# Components:
# --rsh=ssh : Use SSH as remote shell (encrypted tunnel)
# remote-sys:/backup : Remote host and destination path
```

#### Alternative SSH Syntax

```bash
# Modern rsync uses SSH by default
sudo rsync -av --delete -e ssh /etc /home /usr/local remote-sys:/backup

# Or even shorter (SSH is default)
sudo rsync -av --delete /etc /home /usr/local remote-sys:/backup
```

#### Remote to Local Sync

```bash
# Pull files from remote system
rsync -av remote-sys:/remote/path/ /local/path/

# Backup remote system to local
rsync -av remote-sys:/etc/ /backup/remote-etc/
```

### rsync Server Protocol

#### Using an rsync Server

```bash
# Create local directory for mirror
mkdir fedora-devel

# Sync from rsync server (note rsync:// protocol)
rsync -av --delete \
    rsync://archive.linux.duke.edu/fedora/linux/development/rawhide/Everything/x86_64/os/ \
    fedora-devel

# URI components:
# rsync://           : Protocol
# archive.linux.duke.edu : Remote host
# /fedora/...        : Repository path
```

### Advanced rsync Usage

#### Bandwidth Limiting

```bash
# Limit bandwidth to 1000 KB/s
rsync -av --bwlimit=1000 largefile.tar.gz remote-sys:/backup/
```

#### Excluding Files

```bash
# Exclude patterns
rsync -av --exclude='*.tmp' --exclude='*.log' /home/ /backup/

# Exclude from file
rsync -av --exclude-from=exclude-list.txt /home/ /backup/
```

#### Showing Progress

```bash
# Show progress for each file
rsync -av --progress /large/files/ /backup/

# Alternative: overall progress
rsync -av --info=progress2 /large/files/ /backup/
```

---

## Section 8: Best Practices and Strategies

### Compression Strategy

**Choose gzip when:**
- Speed matters
- Files will be frequently accessed
- Standard compatibility needed

**Choose bzip2 when:**
- Archiving for long-term storage
- Disk space is critical
- Compression time is not an issue

### Archiving Strategy

**Use tar+gzip for:**
- Linux/Unix backups
- Preserving file permissions and attributes
- Directory hierarchies
- Incremental backups

**Use zip for:**
- Cross-platform compatibility
- Windows file exchange
- Simple archives

### Backup Strategy with rsync

```bash
# Complete backup strategy script
#!/bin/bash
# Daily backup script

BACKUP_DEST="/media/backup"
LOG_FILE="/var/log/backup.log"

# Check if backup destination is mounted
if [ ! -d "$BACKUP_DEST" ]; then
    echo "Error: Backup destination not available" | tee -a "$LOG_FILE"
    exit 1
fi

# Perform backup
echo "Backup started: $(date)" | tee -a "$LOG_FILE"

rsync -av --delete \
    --exclude='/proc/*' \
    --exclude='/sys/*' \
    --exclude='/dev/*' \
    --exclude='/tmp/*' \
    / "$BACKUP_DEST/" | tee -a "$LOG_FILE"

echo "Backup completed: $(date)" | tee -a "$LOG_FILE"
```

## Exercises (90-minute Lab)

### Lab Setup 

Create a working directory for the lab exercises:

```bash
# Change to home directory
cd ~

# Create lab directory
mkdir -p archive_lab
cd archive_lab

# Verify location
pwd
```

---

### Exercise 1: Basic File Compression with gzip 

**Objective:** Master basic gzip compression and decompression operations.

1. Create test files of various sizes:
   ```bash
   # Create a large text file
   ls -lR /usr > file1.txt
   
   # Create a small text file
   echo "Hello World" > file2.txt
   
   # Create a medium-sized file
   cat /etc/* 2>/dev/null > file3.txt
   ```

2. Check the sizes of your files:
   ```bash
   ls -lh file*.txt
   ```

3. Compress file1.txt and observe the results:
   ```bash
   gzip file1.txt
   ls -lh file1.*
   ```

4. Test the compressed file's integrity:
   ```bash
   gzip -t file1.txt.gz
   echo $?  # Should output 0 for success
   ```

5. View compression statistics:
   ```bash
   gzip -l file1.txt.gz
   ```

6. Decompress the file:
   ```bash
   gunzip file1.txt.gz
   ls -lh file1.*
   ```

7. Compress a file while keeping the original:
   ```bash
   gzip -c file2.txt > file2.txt.gz
   ls -lh file2.*
   ```

8. View compressed file content without decompressing:
   ```bash
   zcat file2.txt.gz
   ```

9. Test different compression levels:
   ```bash
   # Fast compression
   gzip -1 -c file3.txt > file3-fast.txt.gz
   
   # Maximum compression
   gzip -9 -c file3.txt > file3-best.txt.gz
   
   # Compare sizes
   ls -lh file3*.gz
   ```

**Checkpoint Questions:**
- What happens to the original file after gzip compression?
- How can you preserve the original file while compressing?
- What is the trade-off between compression levels?

---

### Exercise 2: Working with bzip2 

**Objective:** Compare bzip2 compression with gzip and understand when to use each.

1. Create a test file for compression comparison:
   ```bash
   cat /etc/* 2>/dev/null > comptest.txt
   ls -lh comptest.txt
   ```

2. Make copies for testing:
   ```bash
   cp comptest.txt comptest-gzip.txt
   cp comptest.txt comptest-bzip2.txt
   ```

3. Compress with gzip and check size:
   ```bash
   gzip comptest-gzip.txt
   ls -lh comptest-gzip.txt.gz
   ```

4. Compress with bzip2 and check size:
   ```bash
   bzip2 comptest-bzip2.txt
   ls -lh comptest-bzip2.txt.bz2
   ```

5. Compare compression ratios:
   ```bash
   gzip -l comptest-gzip.txt.gz
   echo "---"
   ls -lh comptest-bzip2.txt.bz2
   ```

6. Test decompression speed (use time command):
   ```bash
   # Test gzip
   time gunzip comptest-gzip.txt.gz
   
   # Recompress for next test
   gzip comptest-gzip.txt
   
   # Test bzip2
   time bunzip2 comptest-bzip2.txt.bz2
   ```

7. View bzip2 compressed file:
   ```bash
   bzip2 comptest-bzip2.txt
   bzcat comptest-bzip2.txt.bz2 | head -20
   ```

**Checkpoint Questions:**
- Which compression method achieved better compression?
- Which was faster?
- When would you choose bzip2 over gzip?

---

### Exercise 3: Creating tar Archives 

**Objective:** Create, list, and extract tar archives with and without compression.

1. Create a directory structure to archive:
   ```bash
   mkdir -p project/{src,docs,tests}
   echo "main code" > project/src/main.c
   echo "header file" > project/src/main.h
   echo "README content" > project/docs/README.md
   echo "test cases" > project/tests/test.sh
   chmod +x project/tests/test.sh
   ```

2. Create a basic (uncompressed) tar archive:
   ```bash
   tar -cvf project.tar project/
   ls -lh project.tar
   ```

3. List the contents of the archive:
   ```bash
   tar -tf project.tar
   ```

4. List with detailed information:
   ```bash
   tar -tvf project.tar
   ```

5. Create a gzip-compressed tar archive:
   ```bash
   tar -czf project.tar.gz project/
   ls -lh project.tar*
   ```

6. Create a bzip2-compressed tar archive:
   ```bash
   tar -cjf project.tar.bz2 project/
   ls -lh project.tar*
   ```

7. Compare archive sizes:
   ```bash
   ls -lh project.tar*
   # Compare uncompressed, gzip, and bzip2 sizes
   ```

8. Extract to a test directory:
   ```bash
   mkdir test_extract
   tar -xzf project.tar.gz -C test_extract/
   ls -lR test_extract/
   ```

9. Extract only a specific file:
   ```bash
   mkdir partial_extract
   tar -xzf project.tar.gz -C partial_extract/ project/docs/README.md
   ls -lR partial_extract/
   ```

10. Create an archive excluding certain files:
    ```bash
    tar -czf project-no-tests.tar.gz --exclude='tests' project/
    tar -tzf project-no-tests.tar.gz
    ```

**Checkpoint Questions:**
- What is the difference between .tar.gz and .tgz?
- How do you verify what's in an archive before extracting?
- What does the -C option do?

---

### Exercise 4: Working with zip Archives 

**Objective:** Create and manipulate zip archives for cross-platform compatibility.

1. Create a zip archive of the project directory:
   ```bash
   zip -r project.zip project/
   ls -lh project.zip
   ```

2. List the contents of the zip file:
   ```bash
   unzip -l project.zip
   ```

3. Test the zip archive integrity:
   ```bash
   unzip -t project.zip
   ```

4. Create a test file and add it to existing zip:
   ```bash
   echo "New file" > newfile.txt
   zip project.zip newfile.txt
   unzip -l project.zip | grep newfile
   ```

5. Extract the zip archive:
   ```bash
   mkdir zip_extract
   unzip project.zip -d zip_extract/
   ls -lR zip_extract/
   ```

6. Extract only specific files:
   ```bash
   mkdir zip_partial
   unzip project.zip "project/docs/*" -d zip_partial/
   ls -lR zip_partial/
   ```

7. View a file inside the zip without extracting:
   ```bash
   unzip -p project.zip project/docs/README.md
   ```

8. Compare zip with tar.gz:
   ```bash
   ls -lh project.zip project.tar.gz
   ```

**Checkpoint Questions:**
- When would you use zip instead of tar+gzip?
- Can you add files to an existing zip archive?
- How does zip compression compare to gzip?

---

### Exercise 5: Basic rsync Operations 

**Objective:** Synchronize files and directories efficiently with rsync.

1. Create source and destination directories:
   ```bash
   mkdir -p sync_test/{source,destination}
   ```

2. Create files in the source directory:
   ```bash
   echo "File 1" > sync_test/source/file1.txt
   echo "File 2" > sync_test/source/file2.txt
   mkdir sync_test/source/subdir
   echo "File 3" > sync_test/source/subdir/file3.txt
   ```

3. Perform initial sync:
   ```bash
   rsync -av sync_test/source/ sync_test/destination/
   ```

4. Verify the sync:
   ```bash
   ls -lR sync_test/destination/
   ```

5. Run rsync again (no changes):
   ```bash
   rsync -av sync_test/source/ sync_test/destination/
   # Note: minimal output, nothing to sync
   ```

6. Modify a file and sync again:
   ```bash
   echo "Updated content" >> sync_test/source/file1.txt
   rsync -av sync_test/source/ sync_test/destination/
   # Note: only file1.txt is synced
   ```

7. Add a new file and sync:
   ```bash
   echo "New file" > sync_test/source/file4.txt
   rsync -av sync_test/source/ sync_test/destination/
   ```

8. Test the trailing slash behavior:
   ```bash
   # Create new test directories
   mkdir -p slash_test/{dir1,dir2}
   echo "test" > slash_test/dir1/file.txt
   
   # Without trailing slash (copies directory itself)
   rsync -av slash_test/dir1 slash_test/dir2/
   ls -lR slash_test/dir2/
   
   # With trailing slash (copies contents only)
   rm -rf slash_test/dir2/*
   rsync -av slash_test/dir1/ slash_test/dir2/
   ls -lR slash_test/dir2/
   ```

9. Use the --delete option:
   ```bash
   # Remove a file from source
   rm sync_test/source/file2.txt
   
   # Sync without --delete (file remains in destination)
   rsync -av sync_test/source/ sync_test/destination/
   ls sync_test/destination/
   
   # Sync with --delete (removes file from destination)
   rsync -av --delete sync_test/source/ sync_test/destination/
   ls sync_test/destination/
   ```

10. Use dry-run to preview changes:
    ```bash
    echo "Another file" > sync_test/source/file5.txt
    
    # Preview what would be synced
    rsync -avn sync_test/source/ sync_test/destination/
    
    # Actual sync
    rsync -av sync_test/source/ sync_test/destination/
    ```

**Checkpoint Questions:**
- What's the difference between `source` and `source/` in rsync?
- What does the --delete option do?
- How can you test an rsync operation without actually copying files?

---

### Exercise 6: Advanced tar Operations 

**Objective:** Use advanced tar features for selective archiving and extraction.

1. Create a more complex directory structure:
   ```bash
   mkdir -p advanced_tar/{config,logs,data,temp}
   echo "config data" > advanced_tar/config/app.conf
   echo "log entry 1" > advanced_tar/logs/app.log
   echo "log entry 2" > advanced_tar/logs/debug.log
   echo "important data" > advanced_tar/data/data.txt
   echo "temporary" > advanced_tar/temp/temp.txt
   ```

2. Create archive excluding temp directory:
   ```bash
   tar -czf advanced_tar-no-temp.tar.gz --exclude='temp' advanced_tar/
   tar -tzf advanced_tar-no-temp.tar.gz
   ```

3. Create archive excluding multiple patterns:
   ```bash
   tar -czf advanced_tar-clean.tar.gz \
       --exclude='*.log' \
       --exclude='temp' \
       advanced_tar/
   tar -tzf advanced_tar-clean.tar.gz
   ```

4. Extract only specific directory:
   ```bash
   mkdir extract_test
   tar -xzf advanced_tar-no-temp.tar.gz -C extract_test/ advanced_tar/config/
   ls -lR extract_test/
   ```

5. Use wildcards in extraction:
   ```bash
   mkdir wildcard_extract
   tar -xzf advanced_tar-no-temp.tar.gz -C wildcard_extract/ \
       --wildcards 'advanced_tar/*/app.*'
   ls -lR wildcard_extract/
   ```

6. Append files to existing archive:
   ```bash
   # Create uncompressed archive (can't append to compressed)
   tar -cf appendable.tar advanced_tar/config/
   
   # Append more files
   tar -rf appendable.tar advanced_tar/data/
   
   # Verify contents
   tar -tf appendable.tar
   ```

7. Compare archive with filesystem:
   ```bash
   # Modify a file
   echo "modified" >> advanced_tar/config/app.conf
   
   # Compare (will show differences)
   tar -df advanced_tar-no-temp.tar.gz advanced_tar/
   ```

**Checkpoint Questions:**
- Can you append files to a compressed tar archive?
- How do you extract only specific files from an archive?
- What's the difference between --exclude and --wildcards?

---

### Exercise 7: Practical Backup Scenarios 

**Objective:** Implement realistic backup strategies combining multiple tools.

1. Create a project directory with various file types:
   ```bash
   mkdir -p myproject/{src,build,docs}
   
   # Source files
   echo "int main() {}" > myproject/src/main.c
   echo "void helper() {}" > myproject/src/helper.c
   
   # Build artifacts (shouldn't backup)
   echo "compiled code" > myproject/build/main.o
   echo "compiled code" > myproject/build/helper.o
   
   # Documentation
   echo "# Project Docs" > myproject/docs/README.md
   
   # Log files (shouldn't backup)
   echo "log entry" > myproject/build.log
   ```

2. Create a selective backup excluding build artifacts:
   ```bash
   tar -czf myproject-backup.tar.gz \
       --exclude='build' \
       --exclude='*.o' \
       --exclude='*.log' \
       myproject/
   
   # Verify exclusions worked
   tar -tzf myproject-backup.tar.gz
   ```

3. Create a timestamped backup:
   ```bash
   BACKUP_DATE=$(date +%Y%m%d-%H%M%S)
   tar -czf myproject-backup-${BACKUP_DATE}.tar.gz \
       --exclude='build' \
       myproject/
   
   ls -lh myproject-backup-*
   ```

4. Simulate incremental backup with rsync:
   ```bash
   # Create backup location
   mkdir -p backups/myproject
   
   # Initial full backup
   rsync -av myproject/ backups/myproject/
   
   # Modify files
   echo "// Added comment" >> myproject/src/main.c
   echo "New section" >> myproject/docs/README.md
   
   # Incremental sync (only copies changes)
   rsync -av --itemize-changes myproject/ backups/myproject/
   ```

5. Create a backup with verification:
   ```bash
   # Create backup
   tar -czf verified-backup.tar.gz myproject/
   
   # Verify integrity
   tar -tzf verified-backup.tar.gz > /dev/null
   echo "Backup verification: $?"  # 0 = success
   
   # Test extraction
   mkdir verify_extract
   tar -xzf verified-backup.tar.gz -C verify_extract/
   
   # Compare with diff
   diff -r myproject/ verify_extract/myproject/
   ```

6. Create a compressed backup of multiple directories:
   ```bash
   tar -czf multi-backup.tar.gz \
       myproject/ \
       advanced_tar/config/ \
       sync_test/source/
   
   tar -tzf multi-backup.tar.gz | head -20
   ```

**Checkpoint Questions:**
- Why exclude build artifacts from backups?
- What's the advantage of timestamped backup files?
- How would you verify a backup is complete and uncorrupted?

---

### Lab Cleanup 

Remove the test directories created during this lab:

```bash
cd ~
rm -rf archive_lab

# Verify cleanup
ls -la | grep archive
```

## Challenge Questions

### Challenge 1: Compression Fundamentals (10 points)

1. **Question:** Explain the difference between lossless and lossy compression. Give three examples of file types where each would be appropriate.

2. **Question:** A file compresses from 15,738 bytes to 3,230 bytes using gzip. Calculate:
   - The compression ratio
   - The percentage of space saved
   - Show your work

3. **Task:** You have a 500MB log file that you need to compress and archive. Compare the results you would expect from:
   - gzip with default settings
   - gzip with maximum compression (-9)
   - bzip2 with default settings
   
   Explain which you would choose and why for:
   - Long-term archival storage
   - Daily log rotation
   - Sending over a slow network connection

4. **Question:** What happens to file permissions and timestamps when a file is compressed with gzip and then decompressed? Why is this important for system backups?

---

### Challenge 2: gzip and bzip2 Advanced Usage (15 points)

1. **Task:** Write a command that compresses all .txt files in a directory while keeping the original files intact. The compressed files should be stored in a subdirectory called "compressed".

2. **Question:** Explain what each of these commands does differently:
   ```bash
   gzip file.txt
   gzip -c file.txt > file.txt.gz
   cat file.txt | gzip > file.txt.gz
   ```

3. **Task:** You have 100 large log files (*.log) in /var/log that need to be compressed to save space. Write a command that:
   - Compresses all .log files recursively
   - Tests each compressed file for integrity
   - Keeps the original files
   - Logs any compression failures

4. **Question:** When would you use `zcat` instead of `gunzip -c`? Are they functionally identical? What about `zless` vs `gunzip -c | less`?

5. **Task:** Write commands to determine:
   - The original size of a compressed .gz file without decompressing it
   - The compression ratio achieved
   - Whether the compressed file is corrupted

---

### Challenge 3: tar Archive Mastery (20 points)

1. **Task:** Explain the difference between these tar commands:
   ```bash
   tar -cf archive.tar directory/
   tar -czf archive.tar.gz directory/
   tar -cjf archive.tar.bz2 directory/
   ```
   What are the advantages and disadvantages of each?

2. **Question:** In the command `tar -czf backup.tar.gz /home/user`, what do each of the flags mean? Why must `-f` be the last flag?

3. **Task:** You need to create a backup of your home directory excluding:
   - Hidden directories starting with .cache
   - All .tmp files
   - The Downloads directory
   - Any files larger than 100MB
   
   Write the complete tar command to accomplish this.

4. **Question:** What's the difference between these extraction commands?
   ```bash
   tar -xzf archive.tar.gz
   tar -xzf archive.tar.gz file1.txt
   tar -xzf archive.tar.gz --wildcards '*.txt'
   ```

5. **Task:** You have a tar.gz archive and need to:
   - List its contents
   - Verify the archive integrity
   - Extract only files from a specific subdirectory
   - Extract to a different location than the current directory
   
   Write the commands for each step.

6. **Question:** Can you append files to a compressed tar archive (tar.gz or tar.bz2)? Why or why not? What's the workaround if you need to add files to an existing backup?

---

### Challenge 4: zip Archives and Cross-Platform Concerns (10 points)

1. **Question:** Why is the zip format commonly used for exchanging files with Windows users instead of tar.gz? What are the technical reasons?

2. **Task:** Compare the output of these commands:
   ```bash
   tar -czf project.tar.gz project/
   zip -r project.zip project/
   ```
   Which creates a smaller file? Which preserves Unix permissions better? Which is faster?

3. **Task:** You receive a zip file from a Windows user that contains filenames with spaces and special characters. Write commands to:
   - List the contents safely
   - Extract all files
   - Extract only .doc files
   - View the content of a specific text file without extracting

4. **Question:** What is the difference between `unzip -l` and `unzip -v`? When would you use each?

---

### Challenge 5: rsync Efficiency and Behavior (20 points)

1. **Question:** Explain how rsync achieves efficiency compared to regular copy commands like `cp`. What is the "rsync algorithm" and how does it minimize data transfer?

2. **Task:** Demonstrate the difference between these two rsync commands:
   ```bash
   rsync -av source destination
   rsync -av source/ destination
   ```
   Create a scenario showing the different results. Why is this behavior useful?

3. **Question:** What does each option do in this rsync command?
   ```bash
   rsync -av --delete --dry-run --exclude='*.tmp' source/ destination/
   ```
   In what order would you use these options when setting up a new backup?

4. **Task:** You need to backup your home directory to an external drive mounted at /media/backup. Write an rsync command that:
   - Preserves all file attributes
   - Shows progress
   - Deletes files from backup that no longer exist in source
   - Excludes: .cache, .thumbnails, *.tmp, Downloads/
   - Performs a dry run first

5. **Question:** What is the danger of using the `--delete` option with rsync? Give a scenario where it could cause data loss if used incorrectly.

6. **Task:** Explain the output of this rsync command:
   ```bash
   rsync -av source/ destination/
   # Output:
   # sent 135,759 bytes  received 57,870 bytes  387,258.00 bytes/sec
   # total size is 3,230  speedup is 0.02
   ```
   What does "speedup" mean? Why is it 0.02 in this case?

---

### Challenge 6: Network Operations (15 points)

1. **Task:** Write an rsync command that backs up your local /home/user/projects directory to a remote server (remote-host) at /backup/projects using SSH. Include:
   - Compression during transfer
   - Progress indication
   - Preservation of all attributes
   - Deletion of files not in source

2. **Question:** What is the difference between these two network backup methods?
   ```bash
   # Method 1: tar + SSH
   tar -czf - /data | ssh user@remote 'cat > backup.tar.gz'
   
   # Method 2: rsync over SSH
   rsync -avz /data/ user@remote:/backup/
   ```
   What are the advantages of each?

3. **Question:** What is an rsync daemon/server? How does `rsync://` differ from rsync over SSH? When would you use each?

4. **Task:** You need to download (mirror) a public rsync repository. The repository is at:
   - rsync://mirror.example.com/repository/data/
   
   Write a command that:
   - Downloads to local directory "mirror"
   - Syncs only new/changed files
   - Deletes local files not on server
   - Shows progress
   - Limits bandwidth to 5000 KB/s

---

### Challenge 7: Backup Strategies (15 points)

1. **Design Task:** Design a backup strategy for a small web server that includes:
   - /var/www (website files)
   - /etc (configuration files)
   - /home (user data)
   - MySQL databases (assume you can dump to SQL files)
   
   Your strategy should include:
   - Daily incremental backups
   - Weekly full backups
   - Monthly archives
   - Backup retention policy (how long to keep)
   - Backup verification
   
   Write the commands or script outline to implement this.

2. **Question:** Compare these backup approaches:
   - Full backup with tar.gz each time
   - Incremental backup with rsync
   - Incremental backup with tar --listed-incremental
   
   What are the pros and cons of each? When would you use each approach?

3. **Task:** You have a backup created with:
   ```bash
   tar -czf backup-2024-01-15.tar.gz /important/data/
   ```
   Six months later, you need to verify that a specific file (config.txt) exists in this backup without extracting the entire archive. Write the commands to:
   - Check if the file exists in the archive
   - View the file's permissions and timestamp
   - Extract only that file for verification

4. **Question:** Why is it important to test backup restoration regularly? Describe a process for verifying that your backups are actually recoverable.

---

### Challenge 8: Real-World Scenarios (20 points)

1. **Scenario 1 - Disaster Recovery:**
   Your server's hard drive has failed, but you have backups on an external drive created with:
   ```bash
   rsync -av --delete /etc /home /var/www /media/backup/
   ```
   You've installed a fresh OS on a new drive. Write the procedure (commands and steps) to restore your system from this backup. What challenges might you face?

2. **Scenario 2 - Migration:**
   You need to migrate a website from an old server to a new one. The site has:
   - 50,000 files
   - 10GB of data
   - Database content (already migrated)
   - Various symlinks
   - Specific permissions that must be preserved
   
   Write rsync or tar commands to perform this migration. What considerations are important?

3. **Scenario 3 - Incremental Backup System:**
   Design a weekly backup rotation system that keeps:
   - Daily backups for the last 7 days
   - Weekly backups for the last 4 weeks
   - Monthly backups for the last 12 months
   
   Write a bash script outline that manages this rotation, including:
   - Backup creation with timestamps
   - Automatic cleanup of old backups
   - Verification steps

4. **Scenario 4 - Space Optimization:**
   You have 500GB of log files that need archiving. Requirements:
   - Maximum compression
   - Split into manageable 1GB chunks
   - Verify integrity after compression
   - Create checksums for each archive
   
   Write the commands to accomplish this task efficiently.
