# Chapter 24: Writing Your First Script
## Lab Guide with Outline, Exercises, and Challenges

---

## OUTLINE

### Introduction to Shell Scripts

A shell script is a file containing a series of commands that the shell reads and executes as though they were entered directly on the command line. The shell serves as both a powerful command-line interface and a scripting language interpreter, making it possible to automate complex sequences of tasks.

**Key Benefits:**
- Automate repetitive tasks
- Combine multiple commands into programs
- Create custom tools for specific needs
- Improve productivity through automation

---

### 1. What Are Shell Scripts?

Shell scripts are text files containing commands that the shell can execute. Most operations that work on the command line can be used in scripts, and vice versa.

**Basic characteristics:**
- Plain text files
- Contain shell commands
- Execute sequentially
- Can include control structures (covered in later chapters)
- Portable across Unix-like systems

---

### 2. How to Write a Shell Script

Creating and running shell scripts involves three essential steps:

#### 2.1 Write the Script

Scripts are ordinary text files written with a text editor. Good editors for scripts include:
- `vim` - Powerful command-line editor
- `nano` - Simple, beginner-friendly editor
- `gedit` - GNOME desktop text editor
- `kate` - KDE desktop text editor

**Syntax highlighting** helps identify errors by color-coding script elements.

#### 2.2 Make the Script Executable

The system requires explicit permission to execute files as programs.

**Set executable permissions:**
```bash
chmod 755 script_name    # Everyone can execute
chmod 700 script_name    # Only owner can execute
```

**Verify permissions:**
```bash
ls -l script_name
-rwxr-xr-x  # 755 permissions
-rwx------  # 700 permissions
```

#### 2.3 Put the Script in the PATH

For convenient execution without specifying a path, place scripts in a directory listed in the `PATH` environment variable.

**View your PATH:**
```bash
echo $PATH
/home/me/bin:/usr/local/bin:/usr/bin:/bin
```

**Common script locations:**
- `~/bin` - Personal scripts (user only)
- `/usr/local/bin` - Scripts for all users
- `/usr/local/sbin` - Administrative scripts

---

### 3. Script File Format

#### 3.1 The Shebang

Every shell script should begin with a **shebang** line that tells the kernel which interpreter to use.

**Shebang syntax:**
```bash
#!/bin/bash
```

**Components:**
- `#!` - Special two-character sequence (shebang)
- `/bin/bash` - Path to the bash interpreter

**Example - Complete minimal script:**
```bash
#!/bin/bash
# This is our first script.
echo 'Hello World!'
```

#### 3.2 Comments

Comments document your code and are ignored during execution.

**Comment syntax:**
```bash
# This is a comment

echo "Hello"  # Comments can also appear at line ends
```

**Best practices:**
- Start scripts with descriptive comments
- Document complex operations
- Explain non-obvious logic
- Include author and date for important scripts

---

### 4. Creating Your First Script

#### 4.1 Hello World Script

**Create the script:**
```bash
vim hello_world
```

**Script content:**
```bash
#!/bin/bash
# This is our first script.
echo 'Hello World!'
```

**Save and exit vim:** Press `Esc`, then type `:wq`

#### 4.2 Making It Executable

```bash
# Check current permissions
ls -l hello_world
-rw-r--r-- 1 me me 63 2009-03-07 10:10 hello_world

# Add execute permission
chmod 755 hello_world

# Verify new permissions
ls -l hello_world
-rwxr-xr-x 1 me me 63 2009-03-07 10:10 hello_world
```

#### 4.3 Running the Script

**Execute with explicit path:**
```bash
./hello_world
Hello World!
```

**Why the `./` is needed:**
- The current directory (`.`) is typically not in PATH
- Security feature to prevent accidental execution
- Must specify relative or absolute path

**Without path specification (won't work):**
```bash
hello_world
bash: hello_world: command not found
```

---

### 5. Script File Location

#### 5.1 Using ~/bin Directory

Most distributions configure `PATH` to include `~/bin` for personal scripts.

**Create and use ~/bin:**
```bash
# Create the directory
mkdir ~/bin

# Move script there
mv hello_world ~/bin/

# Run from anywhere
hello_world
Hello World!
```

#### 5.2 Updating PATH

If `~/bin` isn't in your PATH, add it manually.

**Add to ~/.bashrc:**
```bash
export PATH=~/bin:"$PATH"
```

**Apply the change:**
```bash
# Re-read .bashrc
source ~/.bashrc
# or
. ~/.bashrc
```

**Verify PATH update:**
```bash
echo $PATH | grep ~/bin
```

#### 5.3 Good Locations for Scripts

**Personal scripts:**
- `~/bin` - User's personal script directory

**System-wide scripts:**
- `/usr/local/bin` - For all users to execute
- `/usr/local/sbin` - For system administrators only

**Important:** Never place personal scripts in `/bin` or `/usr/bin` - these are reserved for the Linux distribution.

---

### 6. Formatting and Readability

#### 6.1 Long Option Names

Using long option names improves script readability.

**Command line (short options):**
```bash
ls -ad
```

**Script (long options, more readable):**
```bash
ls --all --directory
```

**Example in context:**
```bash
#!/bin/bash
# Backup script with readable options

tar --create --gzip --file=backup.tar.gz --verbose ~/Documents
```

#### 6.2 Line Continuation

Break long commands across multiple lines for readability.

**Single-line version:**
```bash
find playground \( -type f -not -perm 0600 -exec chmod 0600 '{}' ';' \) -or \( -type d -not -perm 0700 -exec chmod 0700 '{}' ';' \)
```

**Multi-line version (more readable):**
```bash
find playground \
    \( \
        -type f \
        -not -perm 0600 \
        -exec chmod 0600 '{}' ';' \
    \) \
    -or \
    \( \
        -type d \
        -not -perm 0700 \
        -exec chmod 0700 '{}' ';' \
    \)
```

**Line continuation rules:**
- Backslash (`\`) must be last character on line
- No spaces after backslash
- Works on command line too (though awkward)
- Scripts can use tabs for indentation

---

### 7. Variables and Constants

#### 7.1 Creating Variables

The shell creates variables automatically when you use them.

**Variable assignment:**
```bash
variable=value    # No spaces around =
```

**Example:**
```bash
#!/bin/bash
title="System Information Report"
echo "$title"
```

**Output:**
```
System Information Report
```

#### 7.2 Variable Naming Rules

1. May contain letters, numbers, and underscores
2. Must start with letter or underscore
3. Cannot contain spaces or punctuation
4. Case-sensitive (`Title` ≠ `title`)

**Valid names:**
```bash
username
user_name
userName
_private
var123
```

**Invalid names:**
```bash
1stvar      # Starts with number
user-name   # Contains hyphen
user name   # Contains space
```

#### 7.3 Using Variables

Variables are accessed using parameter expansion.

**Basic usage:**
```bash
#!/bin/bash
name="Alice"
echo "Hello, $name!"
echo "Hello, ${name}!"  # Equivalent with braces
```

**Output:**
```
Hello, Alice!
Hello, Alice!
```

#### 7.4 Variable Expansion Problems

Typos in variable names create new empty variables.

**Example of problem:**
```bash
foo="yes"
echo $foo     # Displays: yes
echo $fool    # Displays: (nothing - empty variable)
```

**Consequences:**
```bash
foo=foo.txt
foo1=foo1.txt
cp $foo $fool    # Expands to: cp foo.txt
# Error: missing destination file operand
```

**Always double-check spelling!**

#### 7.5 Constants vs Variables

**Variables** - Values that may change
**Constants** - Values that remain fixed

**Naming convention:**
```bash
# Constants (uppercase)
TITLE="System Report"
MAX_USERS=100
PI=3.1415

# Variables (lowercase)
current_user="alice"
count=0
```

**Enforcing constant status (optional):**
```bash
declare -r TITLE="Page Title"
# Now TITLE cannot be changed
```

#### 7.6 Assigning Values

**Simple assignments:**
```bash
a=z                          # String
b="a string"                 # String with spaces (needs quotes)
c="a string and $b"          # Variable expansion
d="$(ls -l foo.txt)"         # Command substitution
e=$((5 * 7))                 # Arithmetic expansion
f="\t\ta string\n"           # Escape sequences
```

**Multiple assignments:**
```bash
a=5 b="a string"
```

#### 7.7 Quoting Variables

**Best practice:** Always quote variable expansions.

**Without quotes (can cause problems):**
```bash
mv $filename $filename1    # Word splitting issues
```

**With quotes (safe):**
```bash
mv "$filename" "${filename}1"
```

**Curly braces for disambiguation:**
```bash
filename="myfile"
mv "$filename" "${filename}1"    # Creates myfile1
# Without braces: ${filename1} would be a different variable
```

---

### 8. Here Documents

A **here document** (here script) is a special form of I/O redirection that embeds text directly in a script.

#### 8.1 Here Document Syntax

```bash
command << token
text
text
text
token
```

**Components:**
- `<<` - Here document operator
- `token` - Marker indicating end of text (often `_EOF_`)
- Text between markers goes to command's stdin

#### 8.2 Basic Example

**Using echo (multiple commands):**
```bash
#!/bin/bash
echo "<html>"
echo "  <head>"
echo "    <title>Page Title</title>"
echo "  </head>"
echo "</html>"
```

**Using here document (single command):**
```bash
#!/bin/bash
cat << _EOF_
<html>
  <head>
    <title>Page Title</title>
  </head>
</html>
_EOF_
```

#### 8.3 Here Document Features

**Expansions are performed:**
```bash
#!/bin/bash
TITLE="My Page"
cat << _EOF_
<title>$TITLE</title>
_EOF_
```

**Output:**
```html
<title>My Page</title>
```

**Quotes are treated as literals:**
```bash
cat << _EOF_
"quoted text"
'single quotes'
$variable
_EOF_
```

**Output:**
```
"quoted text"
'single quotes'
(expanded variable value)
```

#### 8.4 Suppressing Expansions

Quote the token to prevent expansions:

```bash
cat << '_EOF_'
$HOME
"$USER"
_EOF_
```

**Output (literal):**
```
$HOME
"$USER"
```

#### 8.5 Indented Here Documents

Use `<<-` to ignore leading tabs (not spaces):

```bash
#!/bin/bash
if true; then
    cat <<- _EOF_
    	This line is indented with a tab
    	This one too
    _EOF_
fi
```

**Note:** Only tabs are ignored, not spaces!

---

### 9. Configuring vim for Script Writing

#### 9.1 Useful vim Settings

**Enable syntax highlighting:**
```vim
:syntax on
```

**Highlight search results:**
```vim
:set hlsearch
```

**Set tab width:**
```vim
:set tabstop=4
```

**Enable auto-indent:**
```vim
:set autoindent
```

#### 9.2 Making Settings Permanent

Add settings to `~/.vimrc` (without leading colons):

```vim
syntax on
set hlsearch
set tabstop=4
set autoindent
set number
set ruler
```

#### 9.3 vim Script Editing Tips

**Open file:**
```bash
vim ~/bin/myscript
```

**Insert mode:** Press `i`

**Normal mode:** Press `Esc`

**Save and quit:** `Esc`, then `:wq`

**Quit without saving:** `Esc`, then `:q!`

**Save without quitting:** `Esc`, then `:w`

---

### 10. Complete Example Script

Here's a complete script incorporating the concepts covered:

```bash
#!/bin/bash
# System Information Report Generator
# Author: Your Name
# Date: 2024-01-15

# Constants
TITLE="System Information Report For $HOSTNAME"
CURRENT_TIME="$(date +"%x %r %Z")"
TIMESTAMP="Generated $CURRENT_TIME, by $USER"

# Generate HTML report
cat << _EOF_
<html>
  <head>
    <title>$TITLE</title>
  </head>
  <body>
    <h1>$TITLE</h1>
    <p>$TIMESTAMP</p>
    <h2>System Uptime</h2>
    <pre>$(uptime)</pre>
  </body>
</html>
_EOF_
```

**Save as:** `~/bin/sys_info_page`

**Make executable:**
```bash
chmod 755 ~/bin/sys_info_page
```

**Run and save output:**
```bash
sys_info_page > report.html
firefox report.html
```

---

## EXERCISES (90-minute lab)

### Setup (5 minutes)

**Prepare your environment:**

1. Create bin directory if needed:
   ```bash
   mkdir -p ~/bin
   ```

2. Verify it's in PATH:
   ```bash
   echo $PATH | grep ~/bin
   ```

3. If not in PATH, add it:
   ```bash
   echo 'export PATH=~/bin:"$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

4. Create a scripts working directory:
   ```bash
   mkdir -p ~/script_lab
   cd ~/script_lab
   ```

---

### Exercise 1: Your First Script (10 minutes)

**Objective:** Create and run a basic shell script.

**Tasks:**

1. Create a simple script:
   ```bash
   vim ~/bin/hello_world
   ```

2. Enter this content:
   ```bash
   #!/bin/bash
   # My first script
   echo 'Hello World!'
   ```

3. Save and exit (`:wq` in vim)

4. Try to run without permissions:
   ```bash
   ~/bin/hello_world
   ```

5. Check current permissions:
   ```bash
   ls -l ~/bin/hello_world
   ```

6. Make executable:
   ```bash
   chmod 755 ~/bin/hello_world
   ```

7. Verify permissions changed:
   ```bash
   ls -l ~/bin/hello_world
   ```

8. Run the script:
   ```bash
   hello_world
   ```

9. Run with explicit path:
   ```bash
   ~/bin/hello_world
   ./hello_world  # If in ~/bin directory
   ```

**Questions to answer:**
- What were the initial permissions?
- What do the permissions 755 mean?
- Why do we need the shebang line?
- Can you run the script without the shebang?

---

### Exercise 2: Understanding PATH (10 minutes)

**Objective:** Learn how the shell finds executables.

**Tasks:**

1. View your current PATH:
   ```bash
   echo $PATH
   ```

2. Display PATH with each directory on separate line:
   ```bash
   echo $PATH | tr ':' '\n'
   ```

3. Create a script in current directory:
   ```bash
   cat > test_path << 'EOF'
   #!/bin/bash
   echo "I'm in $(pwd)"
   EOF
   chmod 755 test_path
   ```

4. Try to run without path:
   ```bash
   test_path
   ```

5. Run with relative path:
   ```bash
   ./test_path
   ```

6. Move to ~/bin and try again:
   ```bash
   mv test_path ~/bin/
   test_path
   ```

7. Find where bash is located:
   ```bash
   which bash
   which ls
   which test_path
   ```

**Questions to answer:**
- Why can't you run test_path without ./ when it's in current directory?
- How many directories are in your PATH?
- What is the which command doing?
- What's the security reason for not including `.` in PATH?

---

### Exercise 3: Working with Variables (15 minutes)

**Objective:** Practice creating and using variables.

**Tasks:**

1. Create a script with variables:
   ```bash
   vim ~/bin/var_test
   ```

2. Enter this content:
   ```bash
   #!/bin/bash
   # Variable demonstration
   
   # Create variables
   name="Alice"
   age=30
   city="Portland"
   
   # Display variables
   echo "Name: $name"
   echo "Age: $age"
   echo "City: $city"
   
   # Use variables in a sentence
   echo "$name is $age years old and lives in $city."
   ```

3. Make executable and run:
   ```bash
   chmod 755 ~/bin/var_test
   var_test
   ```

4. Modify to use constants:
   ```bash
   vim ~/bin/var_test
   ```

5. Update to:
   ```bash
   #!/bin/bash
   # Variable and constant demonstration
   
   # Constants (uppercase)
   PROGRAM_NAME="Variable Test"
   VERSION="1.0"
   
   # Variables (lowercase)
   name="Alice"
   age=30
   
   echo "Program: $PROGRAM_NAME v$VERSION"
   echo "User: $name, Age: $age"
   ```

6. Test variable expansion:
   ```bash
   cat > ~/bin/expansion_test << 'EOF'
   #!/bin/bash
   
   filename="report"
   
   # Without braces - won't work as intended
   echo "$filename1.txt"
   
   # With braces - works correctly
   echo "${filename}1.txt"
   EOF
   chmod 755 ~/bin/expansion_test
   expansion_test
   ```

**Questions to answer:**
- What happens if you misspell a variable name?
- What's the output difference between the two echo statements?
- Why use uppercase for constants and lowercase for variables?
- Do you need quotes around single-word values?

---

### Exercise 4: Command Substitution (10 minutes)

**Objective:** Learn to capture command output in variables.

**Tasks:**

1. Create a script with command substitution:
   ```bash
   vim ~/bin/cmd_sub
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Command substitution examples
   
   # Capture date
   CURRENT_DATE="$(date)"
   echo "Current date: $CURRENT_DATE"
   
   # Capture formatted date
   TIMESTAMP="$(date +'%Y-%m-%d %H:%M:%S')"
   echo "Timestamp: $TIMESTAMP"
   
   # Capture username
   USERNAME="$(whoami)"
   echo "User: $USERNAME"
   
   # Capture directory count
   FILE_COUNT="$(ls -1 | wc -l)"
   echo "Files in current directory: $FILE_COUNT"
   
   # Capture system uptime
   UPTIME="$(uptime)"
   echo "System uptime: $UPTIME"
   ```

3. Make executable and run:
   ```bash
   chmod 755 ~/bin/cmd_sub
   cmd_sub
   ```

4. Try arithmetic expansion:
   ```bash
   cat > ~/bin/math_test << 'EOF'
   #!/bin/bash
   
   a=10
   b=20
   sum=$((a + b))
   product=$((a * b))
   
   echo "$a + $b = $sum"
   echo "$a * $b = $product"
   EOF
   chmod 755 ~/bin/math_test
   math_test
   ```

**Questions to answer:**
- What does the `$(...)` syntax do?
- Can you nest command substitutions?
- What's the difference between `$(command)` and `` `command` ``?
- What operators work with `$(( ))` arithmetic expansion?

---

### Exercise 5: Here Documents (15 minutes)

**Objective:** Master here document syntax for multi-line output.

**Tasks:**

1. Create an HTML generator script:
   ```bash
   vim ~/bin/html_gen
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Simple HTML page generator
   
   TITLE="My Test Page"
   AUTHOR="$USER"
   DATE="$(date +'%B %d, %Y')"
   
   cat << _EOF_
   <!DOCTYPE html>
   <html>
   <head>
       <title>$TITLE</title>
   </head>
   <body>
       <h1>$TITLE</h1>
       <p>Created by: $AUTHOR</p>
       <p>Date: $DATE</p>
       <p>This is a test page generated by a shell script.</p>
   </body>
   </html>
   _EOF_
   ```

3. Make executable and test:
   ```bash
   chmod 755 ~/bin/html_gen
   html_gen > test.html
   firefox test.html &
   ```

4. Create a script with literal here document:
   ```bash
   vim ~/bin/literal_heredoc
   ```

5. Enter:
   ```bash
   #!/bin/bash
   
   echo "With expansion:"
   cat << EOF
   The user is: $USER
   The home is: $HOME
   EOF
   
   echo ""
   echo "Without expansion (quoted token):"
   cat << 'EOF'
   The user is: $USER
   The home is: $HOME
   EOF
   ```

6. Test both versions:
   ```bash
   chmod 755 ~/bin/literal_heredoc
   literal_heredoc
   ```

**Questions to answer:**
- What's the purpose of the token (`_EOF_`)?
- Can you use any word as a token?
- What happens if you quote the starting token?
- Why use here documents instead of multiple echo statements?

---

### Exercise 6: Script with Multiple Features (15 minutes)

**Objective:** Create a practical script combining multiple concepts.

**Tasks:**

1. Create a system information script:
   ```bash
   vim ~/bin/sysinfo
   ```

2. Enter this complete script:
   ```bash
   #!/bin/bash
   # System Information Report
   # Author: Your Name
   # Purpose: Display useful system information
   
   # Constants
   TITLE="System Information Report"
   HOSTNAME="$(hostname)"
   CURRENT_TIME="$(date +'%Y-%m-%d %H:%M:%S %Z')"
   
   # Generate report
   cat << _EOF_
   =====================================
   $TITLE
   =====================================
   
   Generated: $CURRENT_TIME
   System: $HOSTNAME
   User: $USER
   
   System Uptime:
   $(uptime)
   
   Memory Usage:
   $(free -h)
   
   Disk Usage:
   $(df -h / | tail -1)
   
   Current Directory:
   $(pwd)
   
   Files in Home:
   $(ls -1 ~ | wc -l) files
   
   Shell Version:
   $BASH_VERSION
   
   =====================================
   End of Report
   =====================================
   _EOF_
   ```

3. Make executable:
   ```bash
   chmod 755 ~/bin/sysinfo
   ```

4. Run it:
   ```bash
   sysinfo
   ```

5. Save output to file:
   ```bash
   sysinfo > ~/system_report.txt
   cat ~/system_report.txt
   ```

6. Add timestamps to output:
   ```bash
   sysinfo > ~/system_report_$(date +%Y%m%d_%H%M%S).txt
   ls ~/system_report_*
   ```

**Questions to answer:**
- How many variables are used in this script?
- How many command substitutions are there?
- What does `tail -1` do in the df command?
- How would you email this report?

---

### Exercise 7: Quoting and Special Characters (10 minutes)

**Objective:** Understand quoting rules and special character handling.

**Tasks:**

1. Create a quoting test script:
   ```bash
   vim ~/bin/quote_test
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Quoting examples
   
   var="Hello World"
   
   echo "1. No quotes: $var"
   echo "2. Double quotes: \"$var\""
   echo '3. Single quotes: $var'
   echo "4. Escaped dollar: \$var"
   
   # Demonstrate word splitting
   echo "5. Without quotes:"
   echo $var
   
   echo "6. With quotes:"
   echo "$var"
   
   # Special characters
   echo "7. Tab and newline: Hello\tWorld\n"
   echo -e "8. With -e flag: Hello\tWorld\n"
   ```

3. Run and observe:
   ```bash
   chmod 755 ~/bin/quote_test
   quote_test
   ```

4. Test filename with spaces:
   ```bash
   cat > ~/bin/space_test << 'EOF'
   #!/bin/bash
   
   # Create file with space in name
   filename="my file.txt"
   touch "$filename"
   
   # Try to list it
   ls -l "$filename"
   
   # Clean up
   rm "$filename"
   EOF
   chmod 755 ~/bin/space_test
   space_test
   ```

**Questions to answer:**
- What's the difference between single and double quotes?
- When should you quote variables?
- What does the `-e` flag do with echo?
- Why did the script use quotes around `$filename`?

---

### Exercise 8: Debugging Scripts (5 minutes)

**Objective:** Learn basic script debugging techniques.

**Tasks:**

1. Create a script with intentional errors:
   ```bash
   vim ~/bin/buggy_script
   ```

2. Enter (note the typos):
   ```bash
   #!/bin/bash
   # Script with bugs
   
   nmae="Alice"
   age=30
   
   echo "Name: $name"
   echo "Age: $age"
   echo "Summary: $name is $age years old"
   ```

3. Run and observe the problem:
   ```bash
   chmod 755 ~/bin/buggy_script
   buggy_script
   ```

4. Run with debugging:
   ```bash
   bash -x ~/bin/buggy_script
   ```

5. Fix the typo and verify:
   ```bash
   vim ~/bin/buggy_script
   # Change 'nmae' to 'name'
   buggy_script
   ```

6. Add debug mode to script:
   ```bash
   vim ~/bin/debug_demo
   ```

7. Enter:
   ```bash
   #!/bin/bash -x
   # Script with built-in debugging
   
   name="Bob"
   echo "Name is $name"
   echo "Current directory: $(pwd)"
   ```

8. Run and observe detailed output:
   ```bash
   chmod 755 ~/bin/debug_demo
   debug_demo
   ```

**Questions to answer:**
- What does `bash -x` show?
- How did you identify the variable name typo?
- What does the `+` prefix mean in debug output?
- How can you enable debugging for part of a script?

---

## CHALLENGE SECTION

### Challenge 1: Script Writing Concepts (20 questions)

Answer the following questions:

1. **What is a shell script?**

2. **What are the three steps required to create and run a shell script?**

3. **What is the shebang, and why is it important?**

4. **What does `chmod 755` do to a script?**

5. **Why can't you run a script by typing just its name (without ./) when it's in the current directory?**

6. **What is the purpose of the ~/bin directory?**

7. **Where should you put scripts that everyone on the system should be able to run?**

8. **What's the difference between a comment that starts with `#` and one that starts with `#!`?**

9. **What are the three rules for naming variables?**

10. **What's the difference between a variable and a constant in bash?**

11. **Why should you use double quotes around variable expansions?**

12. **What is parameter expansion?**

13. **What does command substitution do? Give the syntax.**

14. **What is a here document?**

15. **What's the advantage of using long option names in scripts?**

16. **What does the backslash character do at the end of a line?**

17. **How do you make a script searchable by PATH?**

18. **What happens if you misspell a variable name in bash?**

19. **What's the purpose of curly braces in `${variable}` notation?**

20. **What does the `source` command do? Give an alternative command.**

---

### Challenge 2: Fix the Bugs (10 scripts)

Each script below has one or more bugs. Identify and fix them:

**Bug 1:**
```bash
#/bin/bash
echo "Hello World"
```

**Bug 2:**
```bash
#!/bin/bash
name ="Alice"
echo "Hello $name"
```

**Bug 3:**
```bash
#!/bin/bash
first-name="Bob"
echo $first-name
```

**Bug 4:**
```bash
#!/bin/bash
TITLE="My Report
echo $TITLE
```

**Bug 5:**
```bash
#!/bin/bash
filename="myfile"
mv $filename $filename1
```

**Bug 6:**
```bash
#!/bin/bash
cat << EOF
This is line 1
This is line 2
_EOF_
```

**Bug 7:**
```bash
#!/bin/bash
count=$((5 + 10)
echo $count
```

**Bug 8:**
```bash
#!/bin/bash
# Get current directory
dir=$(pwd
echo "Directory: $dir"
```

**Bug 9:**
```bash
#!/bin/bash
cat << EOF \
Line 1
Line 2
EOF
```

**Bug 10:**
```bash
#!/bin/bash
file name="my file.txt"
touch $filename
```

---

### Challenge 3: Command Analysis (10 questions)

Explain what each command/script does:

**1. What does this script output?**
```bash
#!/bin/bash
foo="Hello"
bar="World"
echo $foo $bar
```

**2. What's the difference between these two?**
```bash
echo $HOME
echo '$HOME'
```

**3. What will this display?**
```bash
#!/bin/bash
name="Alice"
echo "Hello, ${name}123"
```

**4. What's wrong with this, and how would you fix it?**
```bash
#!/bin/bash
result=$(ls -l)
echo $result
```

**5. What does this create?**
```bash
cat << EOF > output.txt
Line 1
Line 2
EOF
```

**6. Explain this line:**
```bash
TIMESTAMP="$(date +'%Y-%m-%d %H:%M:%S')"
```

**7. What's the purpose of this?**
```bash
export PATH=~/bin:"$PATH"
```

**8. Why use `${variable}` instead of `$variable`?**
```bash
mv "$filename" "${filename}.backup"
```

**9. What does this output?**
```bash
#!/bin/bash
a=5
b=10
echo $((a + b))
```

**10. What's the difference?**
```bash
cat << EOF
$USER
EOF

cat << 'EOF'
$USER
EOF
```

---

### Challenge 4: Write Scripts from Specifications (8 scripts)

Write complete scripts that meet these requirements:

**Script 1: User Info**
Write a script that displays:
- Current username
- User's home directory
- Current shell
- Current working directory

**Script 2: File Counter**
Write a script that:
- Counts files in current directory
- Counts directories in current directory
- Shows total disk usage
- Displays results in a formatted report

**Script 3: Greeting**
Write a script that:
- Stores your name in a variable
- Stores current time in a variable
- Outputs: "Hello [name], the time is [time]"

**Script 4: HTML Page Generator**
Write a script that:
- Accepts no arguments
- Creates an HTML file named page.html
- Includes current date in title
- Contains a paragraph with system information
- Opens in a browser

**Script 5: Backup Namer**
Write a script that:
- Creates backup filenames with timestamps
- Format: backup_YYYYMMDD_HHMMSS.tar.gz
- Displays: "Backup file: [filename]"

**Script 6: Path Lister**
Write a script that:
- Displays each PATH directory on a separate line
- Numbers each directory
- Counts total directories

**Script 7: System Report**
Write a script that:
- Uses here document for output
- Shows: hostname, user, date, uptime
- Formats output nicely with headers
- Saves to ~/system_report.txt

**Script 8: Variable Test Suite**
Write a script that demonstrates:
- String variables
- Numeric variables
- Command substitution
- Arithmetic expansion
- Variable with quotes and spaces

---

### Challenge 5: Advanced Script Writing (5 exercises)

**Exercise 1: Multi-line String Handling**

Create a script that uses a here document to create a complete HTML page with:
- DOCTYPE declaration
- CSS styling embedded in head
- Multiple sections in body
- Variables for title, author, and date
- Output redirected to a file

**Exercise 2: PATH Modification**

Write a script that:
- Checks if ~/bin exists
- Creates it if it doesn't
- Checks if ~/bin is in PATH
- Adds it to ~/.bashrc if missing
- Reports what actions were taken

**Exercise 3: Script Template Generator**

Create a script that generates a template for new scripts with:
- Proper shebang
- Header comments (author, date, purpose)
- Constants section
- Main program section
- Makes the generated script executable

**Exercise 4: Enhanced System Info**

Create a comprehensive system information script that:
- Uses multiple variables
- Uses at least 5 command substitutions
- Uses a here document for output
- Includes: system name, uptime, memory, disk, user info
- Formats output as HTML
- Can be redirected to a file

**Exercise 5: Quote Demonstration**

Write a script that demonstrates all quoting mechanisms:
- Single quotes (no expansion)
- Double quotes (expansion)
- Escaping with backslash
- Here documents with and without quotes
- Show practical examples of when to use each

---

### Challenge 6: Debugging Challenge (5 broken scripts)

Fix all the errors in these scripts:

**Broken Script 1: "report_gen"**
```bash
#!/bin/bash
# System report generator

TITLE = "System Report"
date="$(date)

cat << _EOF_
<html>
<title>$TITLE</title>
<p>Generated: date</p>
_EOF
```

**Broken Script 2: "file_backup"**
```bash
#! /bin/bash
filename=myfile.txt
backup_name=$filename.backup
cp $filename $backup_name
echo "Backed up $file_name to $backup_name"
```

**Broken Script 3: "user_info"**
```bash
#!/bin/bash
user-name=$USER
home-dir=$HOME
echo "User: $user-name"
echo "Home: $home-dir
```

**Broken Script 4: "calc"**
```bash
#!/bin/bash
a=10
b=20
sum=(($a + $b))
echo "$a + $b = $sum"
```

**Broken Script 5: "html_maker"**
```bash
#!/bin/bash
cat << EOF
<html>
  <title>$TITLE</title>
  <body>
    <h1>$HEADING<h1>
  </body>
</html>
EOF
```

---

### Challenge 7: True/False Questions (15 questions)

Mark each statement as True or False and explain why:

1. The shebang must be the first line of a script.

2. Scripts must have a .sh extension to be executed.

3. Variables in bash must be declared before use.

4. Constants in bash cannot be changed once set with `declare -r`.

5. The `source` command and the `.` command are equivalent.

6. Variable names can contain spaces if quoted.

7. `$variable` and `${variable}` always produce the same result.

8. Here documents perform parameter expansion by default.

9. Chmod 755 means only the owner can execute the script.

10. The current directory is usually in the PATH for security reasons.

11. Comments can appear at the end of lines in bash scripts.

12. Single quotes prevent all expansions in bash.

13. A script without a shebang will fail to execute.

14. Long option names are required in scripts for clarity.

15. Scripts can only contain bash commands, not external programs.

---

### Challenge 8: Practical Application

**Scenario:** You're a system administrator who needs to create a daily report script.

**Requirements:**

1. **Script Name:** daily_report

2. **Location:** ~/bin (accessible from PATH)

3. **Output:** HTML file named daily_report_YYYY-MM-DD.html

4. **Content Must Include:**
   - Report title with hostname
   - Generation timestamp
   - System uptime
   - Current memory usage
   - Disk usage for root partition
   - Number of logged-in users
   - Current load average

5. **Additional Requirements:**
   - Use meaningful variable names (constants in UPPERCASE)
   - Use a here document for HTML generation
   - Include comments explaining each section
   - Format output nicely with HTML headings
   - Make script portable (works on different systems)

**Write the complete script meeting all requirements.**

---

### Challenge 9: Code Review Exercise

Review this script and provide feedback on:
- Correctness
- Readability
- Best practices
- Potential improvements

```bash
#!/bin/bash
x="System Report"
d=$(date)
u=$USER
cat << EOF
$x
$d
$u
$(uptime)
EOF
```

**Questions:**
1. Does this script work? Why or why not?
2. What improvements would you suggest?
3. Rewrite it following best practices.
4. How would you make it more maintainable?

---

### Challenge 10: Create Your Own

Design and implement a script that:

1. **Solves a real problem** you have
2. **Uses at least 5 variables** (mix of constants and variables)
3. **Uses at least 3 command substitutions**
4. **Uses a here document** for output
5. **Is well-commented** with clear documentation
6. **Follows naming conventions** (UPPERCASE constants, lowercase variables)
7. **Has proper permissions** (755)
8. **Is in your PATH** (~/bin)

**Ideas:**
- Directory organizer
- Quick note taker
- Project template creator
- Git commit helper
- File renamer
- System snapshot tool

**Document your script with:**
- Purpose statement
- Usage instructions
- Example output
- Explanation of key features

---

## ANSWER KEY - For Instructors

### Challenge 1: Sample Answers

1. A file containing a series of shell commands that the shell executes sequentially
2. Write the script, make it executable (chmod), put it in PATH
3. `#!` - tells kernel which interpreter to use for the script
4. Sets read/write/execute for owner, read/execute for group and others
5. Current directory (.) is not in PATH for security reasons
6. Personal script directory that's typically in user's PATH
7. /usr/local/bin (or /usr/local/sbin for admin scripts)
8. `#!` is shebang (interpreter directive); `#` is a comment
9. Must start with letter/underscore; contain only letters/numbers/underscores; no spaces
10. Bash doesn't distinguish them; convention is UPPERCASE for constants
11. To prevent word splitting and to handle filenames with spaces
12. Replacing `$variable` with its value
13. `$(command)` - captures command output as a string
14. Form of I/O redirection embedding text in script (`command << token`)
15. Improves readability and maintainability
16. Line continuation - allows command to span multiple lines
17. Place in directory listed in PATH (like ~/bin) or add directory to PATH
18. Shell creates new empty variable (no error message)
19. Disambiguates variable name from surrounding text
20. Executes commands from file in current shell; `.` is equivalent

### Challenge 2: Bug Fixes

1. Missing `/` in shebang: should be `#!/bin/bash`
2. Space before `=`: should be `name="Alice"`
3. Hyphens not allowed: use `first_name="Bob"`
4. Missing closing quote: add `"` at end of TITLE line
5. Should be `mv "$filename" "${filename}1"`
6. Token mismatch: use `EOF` not `_EOF_` at end
7. Missing closing `)`: should be `count=$((5 + 10))`
8. Missing closing `)`: should be `dir=$(pwd)`
9. No `\` after `<<`: should be `cat << EOF`
10. Space in variable name: use `filename="my file.txt"` then `touch "$filename"`

### Challenge 3: Sample Answers

1. Outputs: `Hello World`
2. First expands HOME; second prints literal `$HOME`
3. Outputs: `Hello, Alice123`
4. Should quote: `echo "$result"` to preserve formatting
5. Creates file `output.txt` with two lines
6. Stores formatted date/time string in TIMESTAMP variable
7. Adds ~/bin to beginning of PATH
8. Braces prevent `.backup` from being seen as part of variable name
9. Outputs: `15`
10. First expands $USER; second prints literal `$USER`

---

## Additional Resources

**Bash Documentation:**
- `man bash` - Complete bash manual
- `help` - Built-in help command
- `/usr/share/doc/bash` - Additional documentation

**Online Resources:**
- Bash Beginners Guide: https://tldp.org/LDP/Bash-Beginners-Guide/html/
- Advanced Bash Scripting Guide: https://tldp.org/LDP/abs/html/
- Bash Reference Manual: https://www.gnu.org/software/bash/manual/

**Practice:**
- ShellCheck: https://www.shellcheck.net/ - Script analysis tool
- Bash Pitfalls: https://mywiki.wooledge.org/BashPitfalls
- Command Line Challenge: https://cmdchallenge.com/

**Debugging:**
```bash
bash -n script   # Check syntax without executing
bash -x script   # Show each command before executing
bash -v script   # Show input lines as read
```

---

**End of Lab Guide**
