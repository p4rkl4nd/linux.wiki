# TLCL Chapters 1-5: Linux Command Line Lab and Challenges

**Based on "The Linux Command Line" by William Shotts**

## Lab Overview
This lab covers the foundational concepts from the first four chapters of TLCL:
- **Chapter 1**: What Is the Shell?
- **Chapter 2**: Navigation
- **Chapter 3**: Exploring the System
- **Chapter 4**: Manipulating Files and Directories
- **Chapter 5**: Working with Commands

**Prerequisites**: Access to a Linux terminal (physical machine, VM, or WSL)

---

## Part 1: Getting Started with the Shell
*Based on Chapter 1*

### Exercise 1.1: First Contact with the Terminal
1. **Open your terminal emulator**
   - Look for "Terminal", "Konsole", or "GNOME Terminal" in your applications menu
   - Note the shell prompt format: `[username@hostname directory]$`

2. **Try some gibberish commands**
   ```bash
   kaekfjaeifj
   randomstuff123
   ```
   - Observe how bash responds to invalid commands

3. **Practice command history navigation**
   - Press **Up Arrow** to recall previous commands
   - Press **Down Arrow** to cycle through command history
   - Use **Left/Right Arrows** to edit commands on the line

4. **Test basic system information commands**
   ```bash
   date
   uptime
   free
   df
   ```
   - What does each command show you?

### Exercise 1.2: Mouse and Copy-Paste
1. **Practice terminal copy-paste**
   - Highlight text by clicking and dragging (or double-clicking a word)
   - Paste using **middle mouse button** (not Ctrl+V!)
   - Try copying the output of `date` and pasting it elsewhere

---

## Part 2: File System Navigation
*Based on Chapter 2*

### Exercise 2.1: Understanding Where You Are
1. **Find your current location**
   ```bash
   pwd
   ```
   - This shows your "present working directory"

2. **See what's in your current directory**
   ```bash
   ls
   ```

### Exercise 2.2: Absolute vs Relative Pathnames
1. **Navigate using absolute paths**
   ```bash
   cd /usr/bin
   pwd
   ls
   ```

2. **Navigate using relative paths**
   ```bash
   cd ..
   pwd
   cd ./bin
   pwd
   ```

3. **Practice navigation shortcuts**
   ```bash
   cd           # Go home
   pwd
   cd -         # Go back to previous directory
   pwd
   cd ~         # Another way to go home
   ```

### Exercise 2.3: Navigation Challenge
Navigate to each location using the specified path type:
1. Go to `/etc` (absolute path)
2. From `/etc`, go to `/usr/local` (absolute path)
3. From `/usr/local`, go to the parent directory (relative path)
4. Go back home (shortcut)

**Verification**: After each step, run `pwd` to confirm your location.

---

## Part 3: System Exploration
*Based on Chapter 3*

### Exercise 3.1: Mastering the `ls` Command
1. **Basic listing options**
   ```bash
   cd ~
   ls
   ls -l        # Long format
   ls -la       # Show hidden files too
   ls -lt       # Sort by modification time
   ls -lt --reverse  # Reverse the sort
   ```

2. **List multiple directories**
   ```bash
   ls ~ /usr
   ls -l /bin /usr/bin
   ```

3. **Analyze long format output**
   Run `ls -l` in your home directory and identify:
   - File permissions (first column)
   - Number of links
   - Owner and group
   - File size
   - Modification date
   - Filename

### Exercise 3.2: File Type Detective Work
1. **Use the `file` command to identify file types**
   ```bash
   cd /usr/bin
   file bash
   file ls
   file python3
   ```

2. **Create a test file and check its type**
   ```bash
   cd ~
   echo "Hello World" > test.txt
   file test.txt
   ```

### Exercise 3.3: Viewing File Contents
1. **View a text file with `less`**
   ```bash
   less /etc/passwd
   ```
   - Navigate with **Space** (page down), **b** (page up), **q** (quit)
   - Search with **/** followed by a search term

2. **Explore system directories**
   Visit these directories and explore their contents:
   ```bash
   cd /etc
   ls -la
   file passwd shadow hosts

   cd /var/log
   ls -la
   # Try viewing some log files with less (if readable)
   ```

### Exercise 3.4: System Exploration Game
For each directory below, do the following:
1. Navigate to the directory
2. List the contents with `ls -la`
3. Pick an interesting file and determine its type with `file`
4. If it's a text file, view it with `less`

**Directories to explore:**
- `/etc`
- `/usr/share`
- `/var/log` (what you can access as a regular user)
- `/proc` (this is a special virtual filesystem!)

---

## Part 4: File and Directory Manipulation
*Based on Chapter 4*

### Exercise 4.1: Creating Your Playground
1. **Set up a practice area**
   ```bash
   cd ~
   mkdir playground
   cd playground
   pwd
   ```

2. **Create multiple directories**
   ```bash
   mkdir dir1 dir2 dir3
   mkdir -p projects/web/html projects/scripts
   ls -la
   ```

### Exercise 4.2: File Copying Operations
1. **Copy files to your playground**
   ```bash
   cp /etc/passwd .
   cp /etc/hosts .
   ls -l
   ```

2. **Practice copy options**
   ```bash
   cp -v /etc/passwd .          # Verbose mode
   cp -i /etc/passwd .          # Interactive mode (say 'n' to not overwrite)
   ```

3. **Copy files between directories**
   ```bash
   cp passwd dir1/
   cp hosts dir2/
   cp passwd dir3/backup_passwd
   ```

### Exercise 4.3: Moving and Renaming
1. **Rename files**
   ```bash
   mv passwd users_file
   mv hosts network_config
   ls -l
   ```

2. **Move files between directories**
   ```bash
   mv users_file dir1/
   mv dir1/users_file dir2/
   mv dir2/users_file .
   ```

3. **Move directories**
   ```bash
   mkdir temp
   mv dir3 temp/
   ls -la temp/
   ```

### Exercise 4.4: Wildcards and File Operations
1. **Create multiple test files**
   ```bash
   touch file1.txt file2.txt file3.log data1.txt data2.log config.conf
   ls
   ```

2. **Use wildcards for operations**
   ```bash
   ls *.txt          # All .txt files
   ls file*          # Files starting with 'file'
   ls *.[tl]*        # Files ending with .t-something or .l-something

   mkdir text_files log_files
   cp *.txt text_files/
   cp *.log log_files/
   ```

### Exercise 4.5: Cleanup and Removal
1. **Remove files safely**
   ```bash
   rm -i config.conf     # Interactive removal
   ```

2. **Remove directories and their contents**
   ```bash
   rm -r temp/
   rm -rf log_files/     # Force removal without prompts
   ```

3. **Clean up your playground**
   ```bash
   cd ..
   rm -rf playground/
   ```

---

## Part 5: Working with Commands

### Exercise 5.1: Command Types and Identification
1. **Identify different command types**
   ```bash
   type cd        # Shell builtin
   type ls        # May be aliased
   type python3   # Executable program
   type type      # Shell builtin
   ```

2. **Find executable locations**
   ```bash
   which ls
   which python3
   which cd       # This will fail - cd is a builtin
   ```

### Exercise 5.2: Getting Help and Documentation
1. **Get help for builtins**
   ```bash
   help cd
   help type
   help help
   ```

2. **Use --help for programs**
   ```bash
   ls --help
   cp --help
   mkdir --help
   ```

3. **Basic man page usage**
   ```bash
   man ls
   # Use Space, b, q, and /search to navigate
   man cp
   ```

4. **Search for commands**
   ```bash
   apropos copy      # Find commands related to copying
   whatis ls         # One-line description of ls
   ```

### Exercise 5.3: Creating Simple Aliases
1. **Create and use aliases**
   ```bash
   alias ll='ls -la'
   alias lh='ls -lah'
   ll
   lh
   type ll
   ```

2. **View all aliases**
   ```bash
   alias
   ```

3. **Remove an alias**
   ```bash
   unalias ll
   type ll  # Should show "not found"
   ```

---

## Challenges

### Challenge 1: Directory Structure Creation
Create this directory structure in one command using `mkdir -p`:
```
project/
├── src/
│   ├── main/
│   └── test/
├── docs/
└── build/
    ├── debug/
    └── release/
```

### Challenge 2: File System Treasure Hunt
Find the following using commands you've learned:
1. How many files are in `/usr/bin`?
2. What is the largest file in your home directory?
3. Find a file in `/etc` that contains the word "localhost"

### Challenge 3: Navigation Speed Test
Starting from your home directory, navigate to `/usr/bin` and back home in the fewest keystrokes possible.

### Challenge 4: File Organization Master
Create a filing system and organize files by type:
1. Create a directory called `file_sorter` with subdirectories: `documents`, `configs`, `executables`, and `archives`
2. Copy the following files into your `file_sorter` directory:
   - `/etc/passwd`
   - `/etc/hosts`
   - `/etc/fstab`
   - `/usr/bin/ls`
   - `/usr/bin/cat`
3. Use the `file` command to determine each file's type
4. Move each file into the appropriate subdirectory based on its type
5. Create a summary file called `inventory.txt` that lists what's in each subdirectory
6. Use wildcards to copy multiple files at once from `/etc`

### Challenge 5: Hidden Files Detective
1. Navigate to your home directory and find all hidden files and directories
2. Create a new hidden directory called `.secret_lab`
3. Inside `.secret_lab`, create a hidden file called `.important_notes.txt` with some text content
4. Practice showing and hiding these files using different `ls` options
5. Copy a regular file into `.secret_lab` and rename it to start with a dot
6. Demonstrate that you can navigate to and manipulate files in hidden directories

**Investigation Questions**:
- How many hidden files are in your home directory?
- What happens when you use `ls *` vs `ls .*` vs `ls -a`?
- Can you access hidden files/directories if you know their names?

### Challenge 6: Command Documentation Master
1. **Command Analysis Project**
   - Pick 10 different Linux commands (mix of programs and builtins)
   - For each command, determine and document:
     - What type of command it is (`type`)
     - Its location if applicable (`which`)
     - A brief description (`whatis`)
     - At least 3 useful options from its help/man page
   - Create a reference sheet with this information

2. **Help System Navigation**
   - Find a command that has both `--help` and a man page
   - Compare the information provided by each method
   - Use `apropos` to find all commands related to "file"
   - Find and access the man page for a command in section 5 (file formats)

3. **Advanced Alias Creation**
   - Create an alias that combines multiple commands with pipes
   - Example: `alias sizes='du -h | sort -h'`
   - Create at least 3 useful aliases for common tasks
   - Test each alias and document what it does

### Challenge 7: System Command Exploration
1. **Command Discovery Mission**
   - Use `apropos` to find commands related to:
     - Network operations
     - File compression
     - Text processing
     - System monitoring
   - Pick one command from each category and:
     - Read its man page
     - Test it safely (with appropriate options)
     - Document its primary purpose and useful options

2. **Manual Page Mastery**
   - Find a command with a very long man page (like `bash`)
   - Practice navigation: jumping to specific sections, searching for text
   - Find the same command's `info` page (if available) and compare
   - Use the `man` command to find information about man page sections

---

## Lab Summary and Review

### Commands Mastered in This Lab

**Chapter 1 - Shell Basics:**
- Terminal navigation and editing
- Command history (↑↓ arrows)
- Basic system commands: `date`, `uptime`, `free`, `df`

**Chapter 2 - Navigation:**
- `pwd` - Print working directory
- `cd` - Change directory (with shortcuts: `cd`, `cd -`, `cd ~`)
- Understanding absolute vs relative paths

**Chapter 3 - System Exploration:**
- `ls` - List directory contents (options: `-l`, `-a`, `-t`, `--reverse`)
- `file` - Determine file type
- `less` - View file contents (navigation: Space, b, q, /)

**Chapter 4 - File Manipulation:**
- `mkdir` - Create directories (option: `-p`)
- `cp` - Copy files and directories (options: `-v`, `-i`, `-r`)
- `mv` - Move and rename files/directories
- `rm` - Remove files and directories (options: `-i`, `-r`, `-f`)
- Wildcards: `*`, `?`, `[abc]`, `[!abc]`

**Chapter 5 - Working with Commands:**
- `type` - Display command type
- `which` - Display executable location
- `help` - Get help for shell builtins
- `--help` - Display usage information for programs
- `man` - Display manual pages
- `apropos` - Display appropriate commands
- `whatis` - Display one-line manual page descriptions
- `alias` - Create command aliases
- `unalias` - Remove aliases

### Key Concepts Reinforced
1. **File System Hierarchy** - Understanding the Linux directory tree structure
2. **Path Types** - Absolute paths (starting with `/`) vs relative paths
3. **Command Structure** - `command -options arguments`
4. **Command Types** - Executable programs, shell builtins, functions, and aliases
5. **Documentation Systems** - Multiple ways to get help and information
6. **Safety Practices** - Using `-i` for interactive confirmations
7. **Hidden Files** - Files beginning with `.` and how to see them
8. **Efficiency Tools** - Aliases for common command combinations

### Next Steps
You're now ready to tackle Chapter 6 (Redirection) and beyond! The foundation you've built here will support all future Linux command line work.

Remember: **Practice makes perfect**. The more you use these commands in real scenarios, the more natural they'll become.
