# Introduction to Linux: Shell Redirection, STDIO, Pipes & Filters

## Learning Objectives

By the end of this lesson, students will be able to:
- Explain the concept of standard input, output, and error (STDIO)
- Use redirection operators to control data flow
- Chain commands together using pipes
- Apply common filter commands to process text data
- Combine multiple tools to solve real-world data processing tasks
- 'Archive' and compress data

---

### Understanding STDIO

Every program in Linux has three default data streams:

**Standard Input (stdin) - File Descriptor 0**
- Where a program reads its input
- By default, comes from the keyboard
- Can be redirected from files or other commands

**Standard Output (stdout) - File Descriptor 1**
- Where a program writes its normal output
- By default, goes to the terminal screen
- Can be redirected to files or other commands

**Standard Error (stderr) - File Descriptor 2**
- Where a program writes error messages
- By default, goes to the terminal screen (like stdout)
- Can be redirected separately from stdout

Think of these as three separate channels that every program has open. Understanding and controlling these streams is the foundation of powerful shell scripting.

### Redirection Operators

**Output Redirection**
- `>` - Redirect stdout to a file (overwrite)
  ```bash
  ls -l > filelist.txt
  ```
- `>>` - Redirect stdout to a file (append)
  ```bash
  echo "New line" >> log.txt
  ```

**Input Redirection**
- `<` - Redirect stdin from a file
  ```bash
  sort < unsorted.txt
  ```
- `<<` - Here document (multi-line input)
  ```bash
  cat << EOF
  Line 1
  Line 2
  EOF
  ```

### File Descriptors

File descriptors are integer numbers that represent open files or data streams in a process. Every process starts with three pre-opened file descriptors:

**Understanding File Descriptor Numbers**
- **0 = stdin** (Standard Input)
- **1 = stdout** (Standard Output)
- **2 = stderr** (Standard Error)

When you use redirection operators, you're actually manipulating these file descriptors behind the scenes.

**Using File Descriptors in Redirection**
` `1> command 1> output.txt    # Explicitly redirect stdout (same as >)
```bash
command 1> output.txt
```

- `2>` - Redirect stderr to a file
```bash
find / -name "*.txt" 2> errors.txt
```

- `&>` or `2>&1` - Redirect both stdout and stderr
```bash
command &> output_and_errors.txt
command > output.txt 2>&1  # older syntax
```

**Special Redirection**
- `/dev/null` - The bit bucket (discard output)
  ```bash
  command 2> /dev/null  # silence errors
  ```

**Advanced File Descriptor Operations**
```bash
# Redirect both stdout and stderr to different files
command > output.txt 2> errors.txt

# Redirect stderr to stdout's destination
command > output.txt 2>&1

# Redirect stdout to stderr (useful in scripts)
echo "Error message" 1>&2

# Swap stdout and stderr
command 3>&1 1>&2 2>&3 3>&-
```

**Opening Custom File Descriptors**

You can create your own file descriptors (3-9 are commonly used):
```bash
# Open file descriptor 3 for writing
exec 3> myfile.txt
echo "Line 1" >&3
echo "Line 2" >&3
exec 3>&-  # Close file descriptor 3

# Open file descriptor 4 for reading
exec 4< inputfile.txt
read -u 4 line
exec 4>&-  # Close file descriptor 4
```

**Why File Descriptors Matter**
- They give you precise control over where data flows
- Essential for complex shell scripts with multiple output streams
- Allow you to preserve streams while redirecting others
- Enable advanced techniques like logging and error handling

### Pipes: Connecting Commands

The pipe operator `|` connects the stdout of one command to the stdin of another.

```bash
command1 | command2 | command3
```

This creates a pipeline where data flows from left to right. Each command processes the data and passes it along.

**Example:**
```bash
cat /var/log/syslog | grep "error" | wc -l
```

This reads a log file, filters for lines containing "error", and counts them.

**Key Concepts:**
- Pipes allow you to build complex operations from simple tools
- Each command in a pipeline runs simultaneously (not sequentially)
- Data flows in real-time through the pipeline
- The Unix philosophy: "Do one thing and do it well"

### Essential Filter Commands

Filters are programs that read from stdin, process the data, and write to stdout.

**cat** - Concatenate and display files
```bash
cat file.txt                    # Display file
cat file1.txt file2.txt         # Concatenate multiple files
cat -n file.txt                 # Number all lines
```

**grep** - Search for patterns
```bash
grep "error" logfile.txt        # Find lines containing "error"
grep -i "error" file.txt        # Case-insensitive search
grep -v "debug" file.txt        # Invert match (exclude lines)
grep -r "TODO" /home/user       # Recursive search
grep -n "pattern" file.txt      # Show line numbers
```

**sort** - Sort lines of text
```bash
sort file.txt                   # Alphabetical sort
sort -n numbers.txt             # Numeric sort
sort -r file.txt                # Reverse sort
sort -u file.txt                # Sort and remove duplicates
sort -k2 data.txt               # Sort by second field
```

**uniq** - Report or filter out repeated lines (requires sorted input)
```bash
sort file.txt | uniq            # Remove duplicate adjacent lines
sort file.txt | uniq -c         # Count occurrences
sort file.txt | uniq -d         # Show only duplicates
```

**head** - Display the beginning of files
```bash
head file.txt                   # First 10 lines
head -n 20 file.txt             # First 20 lines
head -n 5 *.txt                 # First 5 lines of multiple files
```

**tail** - Display the end of files
```bash
tail file.txt                   # Last 10 lines
tail -n 20 file.txt             # Last 20 lines
tail -f /var/log/syslog         # Follow file (monitor in real-time)
```

**wc** - Word, line, and character count
```bash
wc file.txt                     # Lines, words, characters
wc -l file.txt                  # Count lines only
wc -w file.txt                  # Count words only
```

**cut** - Extract fields from lines
```bash
cut -d',' -f1 data.csv          # Extract first field (comma-delimited)
cut -c1-10 file.txt             # Extract characters 1-10
```

**tr** - Translate or delete characters
```bash
cat file.txt | tr 'a-z' 'A-Z'   # Convert to uppercase
cat file.txt | tr -d ' '        # Delete spaces
cat file.txt | tr -s ' '        # Squeeze repeated spaces
```

**tee** - Read from stdin and write to both stdout and files
```bash
ls -l | tee listing.txt         # Display AND save output
command | tee -a log.txt        # Display and append to file
command | tee file1.txt file2.txt | grep "error"  # Write to multiple files
```

**Compression Tools**

**gzip/gunzip** - Compress/decompress files
```bash
gzip largefile.txt              # Creates largefile.txt.gz
gunzip largefile.txt.gz         # Restores largefile.txt
gzip -c file.txt > file.txt.gz  # Keep original file
zcat file.txt.gz                # View without decompressing
```

**tar** - Archive multiple files
```bash
tar -czf archive.tar.gz dir/    # Create compressed archive
tar -xzf archive.tar.gz         # Extract compressed archive
tar -tzf archive.tar.gz         # List contents
tar -xzf archive.tar.gz file1   # Extract specific file
```

Common tar options:
- `-c` create
- `-x` extract
- `-z` gzip compression
- `-j` bzip2 compression
- `-f` file name
- `-v` verbose
- `-t` list contents

---

## Part 2: Hands-On Lab

### Lab Setup

Create a working directory for this lab:
```bash
mkdir ~/redirection_lab
cd ~/redirection_lab
```

Download sample data:
```bash
# Create sample log file
cat << 'EOF' > server.log
2025-09-30 10:23:15 INFO Server started on port 8080
2025-09-30 10:23:16 INFO Database connection established
2025-09-30 10:25:42 ERROR Failed to load config file
2025-09-30 10:26:03 WARN High memory usage detected: 87%
2025-09-30 10:28:19 INFO User login: alice
2025-09-30 10:28:45 ERROR Database query timeout
2025-09-30 10:30:12 INFO User login: bob
2025-09-30 10:31:55 WARN High memory usage detected: 92%
2025-09-30 10:32:33 ERROR Connection refused: port 5432
2025-09-30 10:35:01 INFO Backup completed successfully
EOF

# Create sample user data
cat << 'EOF' > users.csv
username,email,login_count,last_login
alice,alice@example.com,45,2025-09-29
bob,bob@example.com,12,2025-09-30
charlie,charlie@example.com,78,2025-09-28
diana,diana@example.com,23,2025-09-30
eve,eve@example.com,156,2025-09-29
EOF

# Create sample numbers file
seq 1 100 > numbers.txt
```

### Exercise 1: Basic Redirection

**Task 1.1:** Save a directory listing to a file
```bash
ls -lh > directory_listing.txt
cat directory_listing.txt
```

**Task 1.2:** Append the current date to the listing file
```bash
date >> directory_listing.txt
cat directory_listing.txt
```

**Task 1.3:** Try a command that produces an error, redirect stderr
```bash
ls /nonexistent 2> error_log.txt
cat error_log.txt
```

**Task 1.4:** Redirect both stdout and stderr
```bash
ls /etc /nonexistent &> combined_output.txt
cat combined_output.txt
```

### Exercise 2: Working with Pipes

**Task 2.1:** Find and count all ERROR lines in server.log
```bash
grep "ERROR" server.log | wc -l
```

**Task 2.2:** Display the 5 most recent log entries
```bash
tail -n 5 server.log
```

**Task 2.3:** Find all WARN messages and sort them
```bash
grep "WARN" server.log | sort
```

**Task 2.4:** Count how many unique log levels exist
```bash
cut -d' ' -f3 server.log | sort | uniq
```

**Task 2.5:** Find all user login events
```bash
grep "User login" server.log | cut -d':' -f2
```

### Exercise 3: Complex Pipelines

**Task 3.1:** Find the top 5 largest files in /etc (with error suppression)
```bash
du -h /etc/* 2>/dev/null | sort -rh | head -n 5
```

**Task 3.2:** Count occurrences of each log level
```bash
cut -d' ' -f3 server.log | sort | uniq -c | sort -rn
```

**Task 3.3:** Extract unique usernames from users.csv
```bash
tail -n +2 users.csv | cut -d',' -f1 | sort
```

**Task 3.4:** Find users who logged in on 2025-09-30
```bash
grep "2025-09-30" users.csv | cut -d',' -f1,4
```

**Task 3.5:** Calculate the average of numbers 1-100
```bash
cat numbers.txt | paste -sd+ | bc
# Or using awk
cat numbers.txt | awk '{sum+=$1} END {print sum/NR}'
```

### Exercise 4: Using tee and tail -f

**Task 4.1:** Monitor a file while saving output
```bash
# In one terminal, append to server.log
echo "2025-09-30 10:40:00 INFO New entry" >> server.log

# In another terminal (or same with tee)
tail -f server.log | tee live_monitor.txt
```

**Task 4.2:** Process data and save intermediate results
```bash
cat server.log | grep "ERROR" | tee error_messages.txt | wc -l
```

### Exercise 5: Archive and Compression

**Task 5.1:** Create a compressed archive of your lab directory
```bash
cd ~
tar -czf redirection_lab.tar.gz redirection_lab/
ls -lh redirection_lab.tar.gz
```

**Task 5.2:** List contents without extracting
```bash
tar -tzf redirection_lab.tar.gz | head -n 10
```

**Task 5.3:** Compress a large file and compare sizes
```bash
cd ~/redirection_lab
cp numbers.txt numbers_copy.txt
gzip numbers_copy.txt
ls -lh numbers.txt numbers_copy.txt.gz
```

**Task 5.4:** View compressed file without decompressing
```bash
zcat numbers_copy.txt.gz | head -n 10
```

**Task 5.5:** Create a pipeline that compresses output
```bash
cat server.log | grep "ERROR" | gzip > errors_only.gz
zcat errors_only.gz
```

### Challenge Problems (Optional - if time permits)

**Challenge 1:** Create a command pipeline that:
- Reads server.log
- Extracts only ERROR and WARN messages
- Sorts by timestamp
- Saves to a file called issues.txt
- Also displays the count of total issues

```bash
grep -E "ERROR|WARN" server.log | sort | tee issues.txt | wc -l
```

**Challenge 2:** Find all files in your home directory modified in the last 7 days, sorted by size
```bash
find ~ -type f -mtime -7 2>/dev/null | xargs ls -lh 2>/dev/null | sort -k5 -h
```

**Challenge 3:** Create a one-liner to monitor system CPU usage every 2 seconds
```bash
watch -n 2 "top -bn1 | head -n 5"
# Or with logging
while true; do date >> cpu_log.txt; top -bn1 | head -n 5 | tail -n 3 >> cpu_log.txt; sleep 2; done
```

---

## Assessment Questions

1. What's the difference between `>` and `>>`?
2. How would you discard all error messages from a command?
3. Why does `uniq` usually need sorted input?
4. What does the `-f` flag do with the `tail` command?
5. How would you save command output to a file while also viewing it on screen?

---

## Additional Resources

- `man bash` - Bash manual (see REDIRECTION section)
- `man` pages for each command (e.g., `man grep`)
- [GNU Core Utilities Manual](https://www.gnu.org/software/coreutils/manual/)
- Practice with real log files in `/var/log/`

---

## Summary

Today we learned how to:
- Control where program input comes from and output goes to
- Chain commands together with pipes to create powerful workflows
- Use essential filter commands to process text data
- Compress and archive files
- Monitor files in real-time

These skills form the foundation of efficient Linux system administration and data processing. Practice combining these tools in different ways to solve real problems.
