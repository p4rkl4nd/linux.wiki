# Lab: TLCL Chapters 7 & 8 - Shell Expansion and Keyboard Tricks

**Course:** The Linux Command Line (TLCL)  
**Chapters Covered:** Chapter 7 (Seeing the World as the Shell Sees It) & Chapter 8 (Advanced Keyboard Tricks)  

---

## Overview

### Chapter 7: Seeing the World as the Shell Sees It

This chapter explores how the shell processes commands before execution through various expansion mechanisms. Understanding expansion is crucial for effective command line usage and script writing.

**Key Topics:**
- **Pathname Expansion** - Using wildcards (* and ?) to match filenames
- **Tilde Expansion** - Quick navigation to home directories (~)
- **Arithmetic Expansion** - Performing calculations on the command line
- **Brace Expansion** - Generating multiple strings from patterns
- **Parameter Expansion** - Working with variables and their values
- **Command Substitution** - Using command output as arguments
- **Quoting** - Controlling expansion behavior with quotes and escaping

**Learning Objectives:**
- Understand how bash expands commands before execution
- Use various expansion types to work more efficiently
- Control expansion behavior using proper quoting techniques
- Avoid common pitfalls related to unquoted expansions

### Chapter 8: Advanced Keyboard Tricks

This chapter covers bash's powerful command line editing and history features that dramatically improve productivity and reduce typing.

**Key Topics:**
- **Command Line Editing** - Using keyboard shortcuts for cursor movement and text manipulation
- **Completion** - Tab completion for commands, files, and variables
- **Command History** - Accessing and reusing previous commands
- **History Expansion** - Special shortcuts for repeating commands
- **Incremental Search** - Finding commands in history quickly

**Learning Objectives:**
- Master keyboard shortcuts for efficient command line editing
- Utilize tab completion to reduce typing and errors
- Navigate and search command history effectively
- Use history expansion shortcuts appropriately

---

## Prerequisites

- Completion of TLCL Chapters 1-6
- Basic understanding of the shell prompt and command execution
- Familiarity with basic commands (ls, cd, echo, etc.)
- Access to a Linux terminal (local or SSH)

---

## Lab Setup

Create a dedicated working directory for these exercises:

```bash
mkdir -p ~/tlcl_labs/ch7_8
cd ~/tlcl_labs/ch7_8
```

Create some sample files and directories for testing:

```bash
# Create test directories
mkdir -p Photos/{2023..2025}-{01..03}
mkdir Documents Pictures Music Videos

# Create sample files
touch file1.txt file2.txt file3.doc report.pdf
touch Documents/report{1..5}.txt
touch Pictures/photo{A..E}.jpg
echo "Sample content" > test_file.txt
```

---

## Part 1: Shell Expansion Exercises

### Exercise 1: Pathname Expansion (Wildcards)

**Task 1.1:** List all files in the current directory
```bash
echo *
```

**Task 1.2:** List only .txt files
```bash
echo *.txt
ls -l *.txt
```

**Task 1.3:** List files starting with "file"
```bash
echo file*
```

**Task 1.4:** List files with exactly 9 characters before .txt
```bash
echo ?????????.txt
```

**Task 1.5:** Use character classes to list files starting with uppercase
```bash
echo [[:upper:]]*
```

**Task 1.6:** List all directories (using pathname expansion with trailing slash)
```bash
echo */
```

**Questions:**
- What happened when you used `echo *` vs `ls *`?
- What does the shell do with `*` before passing it to the command?
- What happens if no files match the pattern?

---

- Use history expansion shortcuts appropriately
### Exercise 2: Tilde Expansion

**Task 2.1:** Go to your home directory using tilde
```bash
cd ~
pwd
```

**Task 2.2:** Return to your previous directory
```bash
cd ~/tlcl_labs/ch7_8
pwd
```

**Task 2.3:** View another user's home directory (if available)
```bash
echo ~root
ls -d ~root 2>/dev/null
```

**Task 2.4:** Use tilde in commands
```bash
ls -ld ~/Documents
cp test_file.txt ~/backup_test.txt
```

---

### Exercise 3: Arithmetic Expansion

**Task 3.1:** Perform basic arithmetic
```bash
echo $((2 + 2))
echo $((5 * 3))
echo $((10 / 3))
echo $((10 % 3))
```

**Task 3.2:** Use arithmetic in useful ways
```bash
# Calculate disk space in GB from KB
echo $((1048576 / 1024))

# Calculate days from hours
echo $((168 / 24))

# Use variables in calculations
HOURS=72
echo $((HOURS / 24))
```

**Task 3.3:** Nested arithmetic expansion
```bash
echo $((((5**2)) * 3))
echo $(((5+3) * (10-2)))
```

**Task 3.4:** Integer division demonstration
```bash
echo "Five divided by two equals $((5/2))"
echo "with $((5%2)) left over."
```

---

### Exercise 4: Brace Expansion

**Task 4.1:** Simple brace expansion
```bash
echo Front-{A,B,C}-Back
echo Number_{1..5}
echo {Z..A}
```

**Task 4.2:** Create multiple directories efficiently
```bash
mkdir test_dirs
cd test_dirs
mkdir {Jan,Feb,Mar}_{2024..2025}
ls
cd ..
```

**Task 4.3:** Zero-padded numbers
```bash
echo {01..15}
echo {001..050}
```

**Task 4.4:** Nested brace expansion
```bash
echo a{A{1,2},B{3,4}}b
```

**Task 4.5:** Practical use - create project structure
```bash
mkdir project_2024
cd project_2024
mkdir -p {src,docs,tests}/{python,javascript}
tree .  # If tree is installed, otherwise use ls -R
cd ..
```

**Task 4.6:** Combine with other expansions
```bash
echo {1..3}.{txt,doc,pdf}
touch file{A..C}.{txt,md}
ls
```

---

### Exercise 5: Parameter Expansion

**Task 5.1:** Basic variable usage
```bash
USER_NAME="Alice"
echo $USER_NAME
echo "Hello, $USER_NAME!"
```

**Task 5.2:** View environment variables
```bash
echo $USER
echo $HOME
echo $PWD
echo $SHELL
```

**Task 5.3:** List all variables
```bash
printenv | less
# Press 'q' to quit
```

**Task 5.4:** Demonstrate empty expansion
```bash
echo $NONEXISTENT_VARIABLE
# Notice it expands to nothing
```

---

### Exercise 6: Command Substitution

**Task 6.1:** Basic command substitution
```bash
echo "Current directory: $(pwd)"
echo "Files in directory: $(ls)"
```

**Task 6.2:** Use command output in another command
```bash
ls -l $(which bash)
ls -l $(which cp)
```

**Task 6.3:** Capture today's date
```bash
echo "Today is $(date)"
echo "Today is $(date +%Y-%m-%d)"
```

**Task 6.4:** Complex pipeline in command substitution
```bash
file $(ls -d /usr/bin/* | grep zip)
```

**Task 6.5:** Store command output in variable
```bash
CURRENT_DATE=$(date +%Y-%m-%d)
echo "Backup_$CURRENT_DATE"
touch "backup_$CURRENT_DATE.tar.gz"
```

**Task 6.6:** Older backtick syntax (still works)
```bash
echo "Your shell is: `basename $SHELL`"
```

---

### Exercise 7: Quoting and Escaping

**Task 7.1:** See the effect of unquoted expansion
```bash
echo The total is $100.00
# Notice what happened to $1
```

**Task 7.2:** Single quotes prevent all expansion
```bash
echo 'The total is $100.00'
echo 'Your home directory is $HOME'
```

**Task 7.3:** Double quotes allow some expansion
```bash
echo "The total is \$100.00"
echo "Your home directory is $HOME"
echo "Today is $(date)"
```

**Task 7.4:** Practice with mixed quotes
```bash
echo "I have \$5.00"
echo 'I have $5.00'
echo "Balance for $USER is: \$100.00"
```

**Task 7.5:** Escape characters
```bash
# Create files with special characters (carefully!)
touch "file with spaces.txt"
ls -l file\ with\ spaces.txt
```

**Task 7.6:** Word splitting demonstration
```bash
# Create a file with spaces
touch "my document.txt"

# This breaks (word splitting)
FILE="my document.txt"
ls -l $FILE

# This works (no word splitting)
ls -l "$FILE"
```

**Task 7.7:** Backslash escape sequences
```bash
echo -e "Line 1\nLine 2\nLine 3"
echo -e "Column1\tColumn2\tColumn3"
sleep 2; echo -e "Time's up\a"  # Makes a beep
```

---

## Part 2: Advanced Keyboard Tricks

### Exercise 8: Command Line Editing - Cursor Movement

**Task 8.1:** Practice cursor movement
```bash
# Type this long command but DON'T press Enter yet:
echo "The quick brown fox jumps over the lazy dog"

# Now practice these movements:
# Ctrl-a : Jump to beginning
# Ctrl-e : Jump to end
# Alt-b  : Move back one word
# Alt-f  : Move forward one word
# Ctrl-l : Clear screen
```

**Task 8.2:** More cursor practice
```bash
# Type: "This is a test command with many words"
# Practice moving efficiently without arrow keys
# Use Ctrl-a, Ctrl-e, Alt-b, Alt-f
```

---

### Exercise 9: Text Editing Commands

**Task 9.1:** Character deletion
```bash
# Type: "The quiick brown fox"
# Move cursor to "ii" and use Ctrl-d to delete one character
```

**Task 9.2:** Transpose characters
```bash
# Type: "teh quick brown fox"
# Use Ctrl-t to fix "teh" to "the"
```

**Task 9.3:** Case conversion
```bash
# Type: "the quick brown fox"
# Use Alt-u to convert "quick" to uppercase
# Use Alt-l to convert "BROWN" to lowercase
```

---

### Exercise 10: Cutting and Pasting (Killing and Yanking)

**Task 10.1:** Kill to end of line
```bash
# Type: "This is the first part and this is the second part"
# Move cursor to "and" and press Ctrl-k
# Press Ctrl-y to yank it back
```

**Task 10.2:** Kill to beginning of line
```bash
# Type: "Remove this part but keep this part"
# Move cursor to "keep" and press Ctrl-u
```

**Task 10.3:** Kill word
```bash
# Type: "Remove thisword from the line"
# Move cursor to start of "thisword" and press Alt-d
```

**Task 10.4:** Practice killing and yanking
```bash
# Type: "First Second Third Fourth"
# Kill "Third" with Alt-d
# Move cursor and yank with Ctrl-y
```

---

### Exercise 11: Tab Completion

**Task 11.1:** File completion
```bash
# Type: "ls Doc" and press Tab
# Type: "cd ~/Dow" and press Tab
```

**Task 11.2:** Command completion
```bash
# Type: "date" and press Tab (shows nothing - it's complete)
# Type: "dat" and press Tab twice (shows all commands starting with dat)
```

**Task 11.3:** Path completion
```bash
# Type: "ls /usr/bin/zip" and press Tab
# See multiple matches? Press Tab again
```

**Task 11.4:** Variable completion
```bash
# Type: "echo $HO" and press Tab
# Type: "echo $USER" (after Tab completes it)
```

**Task 11.5:** Multiple matches
```bash
# Type: "ls file" and press Tab
# If multiple matches, press Tab again to see list
# Continue typing to narrow down, then Tab again
```

---

### Exercise 12: Command History

**Task 12.1:** View history
```bash
history | tail -20
```

**Task 12.2:** Re-execute from history
```bash
# Note a command number from history
!<number>  # Replace <number> with actual number
```

**Task 12.3:** Navigate history with arrows
```bash
# Press Up arrow multiple times
# Press Down arrow to move forward
# Press Enter to execute a command
```

**Task 12.4:** Execute last command
```bash
echo "This is a test"
!!  # Repeats the last command
```

**Task 12.5:** Repeat last command starting with...
```bash
ls -l
cd /tmp
!ls  # Repeats the last command starting with 'ls'
```

---

### Exercise 13: Incremental History Search

**Task 13.1:** Basic incremental search
```bash
# Press Ctrl-r
# Type: "echo"
# Press Ctrl-r again to find next match
# Press Enter to execute or Ctrl-j to edit
```

**Task 13.2:** Search and modify
```bash
# Press Ctrl-r
# Type: "mkdir"
# Press Ctrl-j to put it on command line
# Modify the command
# Press Enter to execute
```

**Task 13.3:** Search tips
```bash
# After pressing Ctrl-r:
# - Keep typing to refine search
# - Ctrl-r again for next match
# - Ctrl-g or Ctrl-c to cancel search
```

---

### Exercise 14: History Expansion

**Task 14.1:** Last argument shortcut
```bash
mkdir /tmp/test_directory
cd !$  # Uses last argument from previous command
pwd
```

**Task 14.2:** All arguments
```bash
echo one two three
echo !*  # Uses all arguments from previous command
```

**Task 14.3:** History expansion with safety
```bash
# Type: !ls:p  # Shows what would execute without running it
# Then press Up arrow and Enter to execute
```

---

## Challenge Problems

### Challenge 1: Expansion Mastery
Create a single command that uses at least three different types of expansion to:
- Create directories for a 3-year photo archive (2023-2025)
- With subdirectories for each quarter (Q1-Q4)
- Print completion message with current date

---

### Challenge 2: Efficient File Renaming
You have files named photo1.jpg through photo20.jpg. Use brace expansion and a loop (preview for future chapters) to rename them to vacation_photo_01.jpg through vacation_photo_20.jpg.

**Hint:** You'll need to combine brace expansion with command substitution.

---

### Challenge 3: Quoting Challenge
Create a single echo command that outputs exactly this text (including quotes):
```
The price is $50 and my home is "/home/username"
```

---

### Challenge 4: History Navigation Speed Test
1. Execute at least 20 different commands
2. Use only keyboard shortcuts (no arrows) to:
   - Find a command from 10+ commands ago using incremental search
   - Modify it
   - Execute it
3. Time yourself!

---

### Challenge 5: Build a File Processing Command
Create a command that:
- Lists all .txt files in the current directory
- Counts the number of lines in each
- Saves the output to a file named report_YYYY-MM-DD.txt (with today's date)

Use command substitution and redirection.

---

## Assessment Questions

### Chapter 7: Shell Expansion

1. **Expansion Basics**
   - What happens to `*` before a command receives it?
   - In what order does bash perform expansions?

2. **Pathname Expansion**
   - How do you list files that have exactly 5 characters in their name?
   - What's the difference between `*` and `?` wildcards?
   - How do you match files starting with an uppercase letter?

3. **Arithmetic Expansion**
   - How do you calculate 15 + 27 on the command line?
   - What's the result of `echo $((10 / 3))` and why?
   - How do you calculate 5 to the power of 3?

4. **Brace Expansion**
   - What's the output of `echo {A..Z}`?
   - How do you create directories named Jan_2024 through Dec_2024 with one command?
   - Can brace expansion be nested? Give an example.

5. **Quoting**
   - What's the difference between single quotes and double quotes?
   - How do you include a literal dollar sign in a double-quoted string?
   - When should you use backslash escaping?

6. **Command Substitution**
   - What's the syntax for command substitution?
   - How do you store the output of `date` in a variable?
   - What's the difference between `$(command)` and `` `command` ``?

### Chapter 8: Keyboard Tricks

7. **Cursor Movement**
   - What key combo moves the cursor to the beginning of the line?
   - How do you move forward one word?
   - What does Ctrl-l do?

8. **Text Editing**
   - How do you delete from the cursor to the end of the line?
   - What's the difference between Ctrl-d and Backspace?
   - How do you transpose two characters?

9. **History**
   - How do you view your command history?
   - What does `!!` do?
   - How do you search history incrementally?
   - What key combination starts a reverse incremental search?

10. **Completion**
    - What key activates tab completion?
    - What happens if you press Tab twice?
    - Can tab completion work with variables? How?

11. **Efficiency**
    - Why is it recommended to use Ctrl-a instead of holding left arrow?
    - What's the fastest way to re-execute a command from 50 commands ago?
    - How can you clear your screen without typing "clear"?

---

## Practical Scenarios

### Scenario 1: System Administrator Tasks
You need to create backup directories for multiple servers. Use expansion to create:
```
backups/server{01..10}/{daily,weekly,monthly}
```

### Scenario 2: Developer Workflow
You're working on a project and need to:
1. Create source files: main.{c,h}, utils.{c,h}, config.{c,h}
2. Navigate efficiently between files
3. Reuse compilation commands from history

### Scenario 3: Data Analysis
You have 100 data files named data001.txt through data100.txt. Use expansion and command substitution to:
- List them all
- Count total lines across all files
- Create a summary report

---

## Tips and Best Practices

### Shell Expansion
1. **Always quote variables** when they might contain spaces: `"$FILENAME"`
2. **Use brace expansion** for repetitive tasks instead of typing multiple commands
3. **Test expansions** with `echo` before using in destructive commands
4. **Understand the order** of expansion to predict command behavior

### Keyboard Efficiency
1. **Practice keyboard shortcuts** until they become muscle memory
2. **Use incremental search** (Ctrl-r) instead of pressing Up arrow repeatedly
3. **Learn word-based movement** (Alt-f, Alt-b) for faster navigation
4. **Use tab completion** religiously to avoid typos
5. **Keep fingers on home row** - avoid reaching for the mouse or arrow keys

### History Management
1. **Use history search** for complex commands you've run before
2. **Add `:p` to history expansion** to preview before executing
3. **Combine history with editing** for quick command variations

---

## Additional Resources

- **Man Pages:** `man bash` (search for EXPANSION and HISTORY)
- **Bash Reference Manual:** 
  - [Shell Expansions](http://www.gnu.org/software/bash/manual/bashref.html#Shell-Expansions)
  - [Readline Interaction](http://www.gnu.org/software/bash/manual/bashref.html#Command-Line-Editing)
- **Practice Sites:**
  - Create an expansion cheat sheet for quick reference
  - Practice keyboard shortcuts in a test file
- **TLCL Book:** Re-read Chapters 7 & 8 for detailed explanations

---

## Summary

### Chapter 7 Key Takeaways
- The shell performs multiple types of expansion before executing commands
- Pathname expansion uses wildcards to match filenames
- Brace expansion efficiently generates multiple strings
- Arithmetic expansion handles calculations
- Command substitution captures command output
- Proper quoting controls expansion behavior and prevents errors

### Chapter 8 Key Takeaways
- Bash provides extensive keyboard shortcuts for command line editing
- Cursor movement commands enable fast navigation without arrow keys
- Kill and yank operations provide clipboard-like functionality
- Tab completion reduces typing and prevents typos
- Command history preserves previous commands for reuse
- Incremental search quickly finds commands in history
- Mastering these tools dramatically improves command line efficiency

### Next Steps
Practice these concepts daily in your regular work. The more you use expansions and keyboard shortcuts, the more natural they'll become. In the next chapters, you'll learn about I/O redirection and permissions, which will build on these fundamental skills.

---

Good luck, and remember: efficiency on the command line comes with practice!
