# Introduction to Linux Shell Lab Exercises

## Objectives
By the end of this lab, students will be able to:
- Navigate the Linux file system using command-line interfaces
- Manipulate files and directories
- Understand and modify shell environments
- Use basic file inspection and manipulation commands
- Understand file permissions and ownership

## Lab Duration: Approximately 2 hours

### Pre-Lab Setup
- Ensure you have access to the Google Cloud Environment logged in with your Parkland Student ID.
- Acces the cloud shell via [shell.cloud.googl.com](https://shell.cloud.google.com)

*It takes a minute for your GCP shell virual machine to start.*

This will launch a Cloud Shell Editor.  Your shell terminal is available in a tab at the bottom labelled 'cloudshell'.

Install some tools by running the following commands in your GCP shell.

```
sudo apt-get -y install tree
```

### Part 1: Basic Navigation and File System Exploration (30 minutes)

#### Exercise 1.1: File System Navigation
 - Open a terminal window
 - Use the `pwd` command to print your current working directory
 - List the contents of the current directory using `ls`
 - Use `ls -l` to see detailed file information
 - Use `ls -a` to show hidden files
 - Use `ls -la` to show long listing and hidden files.
 - Navigate to the root directory using `cd /`
 - See what files & directories can be found in the `root` directory.
 - `cd` in root's home directory, `/root`.
 - Navigate back to your home directory using `cd ~`
 - Use `cd ..` to move up one directory
 - Practice relative and absolute path navigation

#### Exercise 1.2: Directory Creation and Exploration
Setup: Make sure you start in your home directory by using `cd ~` or `cd` without arguments.
 - Create a new directory for the lab using `mkdir linux_lab`
 - Change into the new directory
 - Create subdirectories:
   ```
   mkdir documents
   mkdir programs
   mkdir backup
   ```
 - Use `tree` or `find .` to visualize the directory structure

### Part 2: File Manipulation (30 minutes)

#### Exercise 2.1: File Creation and Editing
 - Create a new text file using `touch sample.txt`
 - Use `nano sample.txt` to edit the file
   - Write a few lines of text
   - Save and exit (Ctrl+X, then Y)
 - Use `cat sample.txt` to display file contents
 - Copy the file to the `documents` directory:
   ```
   cp sample.txt documents/
   ```
 - Move the original file to the `backup` directory:
   ```
   mv sample.txt backup/
   ```

#### Exercise 2.2: File Inspection
 - In the `backup` directory, use these commands to inspect the file:
   - `head sample.txt` (first 10 lines)
   - `tail sample.txt` (last 10 lines)
   - `wc sample.txt` (word, line, character count)
   - `grep "search_term" sample.txt` (search for specific text)

### Part 3: Shell Environment and Permissions (30 minutes)

#### Exercise 3.1: Shell Environment
 - View current environment variables:
   ```
   env
   ```
 - Print your current shell:
   ```
   echo $SHELL
   ```
 - Create a custom environment variable:
   ```
   MYVAR="Linux Lab"
   echo $MYVAR
   ```
 - Use `export` to make the variable persistent in the current session

#### Exercise 3.2: File Permissions
 - Create a new file and check its initial permissions:
   ```
   touch permissions_demo.txt
   ls -l permissions_demo.txt
   ```
 - Modify file permissions using `chmod`:
   ```
   chmod 644 permissions_demo.txt  # Read/write for owner, read-only for others
   chmod u+x permissions_demo.txt  # Add execute permission for owner
   ```
 - Change file ownership using `chown`:
   ```
   sudo chown root:root permissions_demo.txt
   ```

### Part 4: Advanced File Operations (30 minutes)

#### Exercise 4.1: Searching and Filtering
 - Use `find` to locate files:
```
   find . -name "*.txt"
   sudo find /var -type f -mtime -7  # Files modified in last 7 days
   # Count the number of these files
   sudo find /var -type f -mtime -7 | wc -l
```

 - Use `grep` for text searching:
   ```
   grep -R "search_term" /path/to/search
   ```

#### Exercise 4.2: File Compression and Archiving
 - Create a tar archive:
   ```
   tar -cvf lab_backup.tar linux_lab/
   ```
 - Compress the archive:
   ```
   gzip lab_backup.tar
   ```
 - Extract the archive:
   ```
   tar -xvzf lab_backup.tar.gz
   ```

<!-- 
### Bonus Challenges
- Write a simple bash script to automate a file management task
- Explore additional command-line tools like `sed`, `awk`
- Set up a cron job for automated backups

### Submission
Students should document their commands and create a report detailing:
- Commands used in each exercise
- Challenges encountered
- Key learnings about Linux shell operations

### Grading Rubric
- Completion of all exercises: 70%
- Bonus challenges: 20%
- Lab report quality: 10%

### Additional Resources
- Linux Documentation Project (tldp.org)
- Man pages (`man command`)
- Online Linux command references
-->
