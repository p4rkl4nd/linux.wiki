# Chapter 11: The Environment - Educational Materials

## Course Outline with Command Line Examples

### 1. Introduction to the Shell Environment
The shell maintains information during a session called the **environment**. Programs use this data to determine system configuration and adjust their behavior.

**Key Concepts:**
- Environment variables
- Shell variables
- Aliases
- Shell functions

---

### 2. What is Stored in the Environment?

#### 2.1 Types of Data
- **Environment variables**: Available to all child processes
- **Shell variables**: Local to the current shell instance
- **Aliases**: Command shortcuts
- **Shell functions**: Programming constructs (covered in Part 4)

#### 2.2 Examining the Environment

**View all environment variables:**
```bash
printenv | less
```

**View a specific variable:**
```bash
printenv USER
```

**View shell and environment variables:**
```bash
set | less
```

**View variable contents using echo:**
```bash
echo $HOME
echo $PATH
echo $USER
```

**View aliases:**
```bash
alias
```

#### 2.3 Important Environment Variables

| Variable | Purpose | Example Value |
|----------|---------|---------------|
| **DISPLAY** | Display for graphical environment | :0 |
| **EDITOR** | Default text editor | nano, vim |
| **SHELL** | User's default shell | /bin/bash |
| **HOME** | Home directory path | /home/me |
| **LANG** | Character set and language | en_US.UTF-8 |
| **OLDPWD** | Previous working directory | /home/me/Documents |
| **PAGER** | Program for paging output | /usr/bin/less |
| **PATH** | Directories searched for executables | /usr/bin:/bin:/usr/sbin |
| **PS1** | Shell prompt string | [\u@\h \W]\$ |
| **PWD** | Current working directory | /home/me |
| **TERM** | Terminal type | xterm-256color |
| **TZ** | Time zone | America/New_York |
| **USER** | Username | me |

---

### 3. How the Environment is Established

#### 3.1 Shell Session Types

**Login Shell Session:**
- Prompted for username and password
- Examples: Virtual console, SSH login, graphical login

**Non-Login Shell Session:**
- No authentication prompt
- Examples: Terminal emulator in GUI

#### 3.2 Startup Files

**Login Shell Startup Files (read in order):**
1. `/etc/profile` - Global configuration for all users
2. `~/.bash_profile` - User's personal startup file (first choice)
3. `~/.bash_login` - Alternative if .bash_profile missing
4. `~/.profile` - Fallback option (default in Debian/Ubuntu)

**Non-Login Shell Startup Files:**
1. `/etc/bash.bashrc` - Global configuration
2. `~/.bashrc` - User's personal configuration

**View startup files:**
```bash
ls -a ~/ | grep bash
cat ~/.bashrc
less /etc/profile
```

#### 3.3 Understanding a Startup File

**Example from .bash_profile:**
```bash
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
    . ~/.bashrc
fi

# User specific environment and startup programs
PATH=$PATH:$HOME/bin
export PATH
```

**Key elements:**
- Comments start with `#`
- Conditional logic to source .bashrc
- PATH modification using parameter expansion
- Export command to make variables available to child processes

---

### 4. Working with the PATH Variable

**View current PATH:**
```bash
echo $PATH
```

**Add a directory to PATH (temporary):**
```bash
PATH=$PATH:$HOME/bin
```

**Example of parameter expansion:**
```bash
foo="This is some "
echo $foo
foo=$foo"text."
echo $foo
```

---

### 5. Parent and Child Process Environments

#### 5.1 Child Processes Cannot Modify Parent Environment

**Demonstration:**
```bash
# Set a shell variable in parent shell
foo="bar"

# Launch a child shell
bash

# Try to view the variable (will be empty)
echo $foo

# Set a different value in child
foo="barbar"

# Exit child shell
exit

# View original value in parent (unchanged)
echo $foo
```

#### 5.2 Using export to Make Variables Available

**Create shell variable:**
```bash
FOO="bar"
bash
echo $FOO    # Empty - not inherited
exit
```

**Export as environment variable:**
```bash
export FOO="bar"
bash
echo $FOO    # Shows "bar" - inherited by child
exit
```

#### 5.3 Temporary Environment Variables

**Run a command with temporary environment:**
```bash
MANWIDTH=75 man ls
```

**Create an alias for this:**
```bash
alias man='MANWIDTH=75 man'
```

---

### 6. Modifying the Environment

#### 6.1 Which Files to Modify

**Best Practices:**
- Add directories to PATH or define environment variables: `~/.bash_profile` or `~/.profile`
- Everything else (aliases, shell options): `~/.bashrc`
- Avoid modifying system-wide files in `/etc` unless you're the system administrator

#### 6.2 Text Editors

**Graphical editors:**
- gedit (GNOME)
- kedit (KDE)

**Text-based editors:**
- nano (beginner-friendly)
- vi/vim (powerful but complex)

#### 6.3 Editing .bashrc

**Always create a backup first:**
```bash
cp ~/.bashrc ~/.bashrc.bak
```

**Edit the file:**
```bash
nano ~/.bashrc
```

**Example additions:**
```bash
# Change umask to make directory sharing easier
umask 0002

# Ignore duplicates in command history and increase
# history size to 1000 lines
export HISTCONTROL=ignoredups
export HISTSIZE=1000

# Add some helpful aliases
alias l.='ls -d .* --color=auto'
alias ll='ls -l --color=auto'
```

#### 6.4 Understanding the Additions

| Configuration | Purpose |
|---------------|---------|
| `umask 0002` | Sets default permissions for new files/directories |
| `export HISTCONTROL=ignoredups` | Prevents duplicate commands in history |
| `export HISTSIZE=1000` | Increases command history to 1000 lines |
| `alias l.='ls -d .* --color=auto'` | Shows hidden files/directories |
| `alias ll='ls -l --color=auto'` | Long format directory listing |

---

### 7. Activating Changes

**Option 1: Close and reopen terminal**

**Option 2: Source the file immediately:**
```bash
source ~/.bashrc
```

**Alternative shorthand:**
```bash
. ~/.bashrc
```

**Test your changes:**
```bash
ll
l.
echo $HISTSIZE
```

---

### 8. Key Commands Summary

| Command | Purpose |
|---------|---------|
| `printenv` | Display environment variables |
| `printenv VAR` | Display specific variable |
| `set` | Display shell and environment variables |
| `echo $VAR` | Display variable value |
| `alias` | Display or create aliases |
| `export VAR=value` | Create environment variable |
| `source file` | Execute file in current shell |
| `. file` | Shorthand for source |

---

## Lab Exercises (90 Minutes)

### Exercise 1: Exploring the Environment 

**Objective:** Familiarize yourself with viewing and understanding environment variables.

**Tasks:**

1. Display all environment variables and pipe to less:
   ```bash
   printenv | less
   ```

2. Find and display these specific variables:
   ```bash
   printenv USER
   printenv HOME
   printenv PATH
   printenv SHELL
   ```

3. Use echo to display the same variables:
   ```bash
   echo $USER
   echo $HOME
   echo $PATH
   echo $SHELL
   ```

4. Count how many environment variables you have:
   ```bash
   printenv | wc -l
   ```

5. View all aliases currently defined:
   ```bash
   alias
   ```

6. Use set to view both shell and environment variables, then search for your username:
   ```bash
   set | grep $USER
   ```

**Questions to answer:**
- What is your current PATH value?
- How many directories are in your PATH?
- What is your default shell?
- What is your home directory?

---

### Exercise 2: Understanding Startup Files 

**Objective:** Locate and examine bash startup files.

**Tasks:**

1. List all bash-related files in your home directory:
   ```bash
   ls -la ~/ | grep bash
   ```

2. View the contents of your .bashrc file:
   ```bash
   cat ~/.bashrc
   ```

3. View your .bash_profile or .profile:
   ```bash
   cat ~/.bash_profile
   # OR
   cat ~/.profile
   ```

4. Check if the system-wide profile exists:
   ```bash
   ls -l /etc/profile
   ```

5. Look for the system-wide bashrc:
   ```bash
   ls -l /etc/bash.bashrc
   # OR (on some systems)
   ls -l /etc/bashrc
   ```

6. Count the number of lines in your .bashrc:
   ```bash
   wc -l ~/.bashrc
   ```

7. Find all aliases defined in .bashrc:
   ```bash
   grep alias ~/.bashrc
   ```

**Questions to answer:**
- Which startup files exist on your system?
- How many aliases are defined in your .bashrc?
- Does your .bash_profile source your .bashrc?

---

### Exercise 3: Parent and Child Processes 

**Objective:** Understand how environment variables are inherited by child processes.

**Tasks:**

1. Create a shell variable in your current shell:
   ```bash
   MY_VAR="Hello from parent"
   echo $MY_VAR
   ```

2. Start a child bash shell and check if MY_VAR exists:
   ```bash
   bash
   echo $MY_VAR
   ```
   (It should be empty)

3. While still in the child shell, create a new value:
   ```bash
   MY_VAR="Hello from child"
   echo $MY_VAR
   ```

4. Exit the child shell and check the parent's value:
   ```bash
   exit
   echo $MY_VAR
   ```

5. Now export the variable and test inheritance:
   ```bash
   export MY_VAR="Exported value"
   bash
   echo $MY_VAR
   ```
   (Should show the value)

6. Try to change it in the child:
   ```bash
   MY_VAR="Changed in child"
   echo $MY_VAR
   exit
   ```

7. Check the parent's value again:
   ```bash
   echo $MY_VAR
   ```
   (Should still be "Exported value")

**Questions to answer:**
- What happens to shell variables when you start a child process?
- What happens to exported environment variables?
- Can a child process modify the parent's environment?

---

### Exercise 4: Working with PATH 

**Objective:** Understand and manipulate the PATH variable.

**Tasks:**

1. Display your current PATH:
   ```bash
   echo $PATH
   ```

2. Display PATH with each directory on a separate line:
   ```bash
   echo $PATH | tr ':' '\n'
   ```

3. Count how many directories are in PATH:
   ```bash
   echo $PATH | tr ':' '\n' | wc -l
   ```

4. Create a bin directory in your home:
   ```bash
   mkdir -p ~/bin
   ```

5. Add it to your PATH temporarily:
   ```bash
   PATH=$PATH:$HOME/bin
   echo $PATH
   ```

6. Create a simple script in ~/bin:
   ```bash
   echo '#!/bin/bash' > ~/bin/hello
   echo 'echo "Hello from my bin directory!"' >> ~/bin/hello
   chmod +x ~/bin/hello
   ```

7. Test if you can run it without specifying the full path:
   ```bash
   hello
   ```

8. Open a new terminal and try running hello again (it won't work until you add it to .bashrc)

**Questions to answer:**
- How many directories are in your PATH?
- Why can you run commands like `ls` without typing `/bin/ls`?
- What happens to PATH changes when you open a new terminal?

---

### Exercise 5: Creating and Using Aliases 

**Objective:** Create useful command aliases.

**Tasks:**

1. Create temporary aliases (valid only in current session):
   ```bash
   alias ll='ls -lh'
   alias la='ls -A'
   alias llt='ls -lht'
   alias ..='cd ..'
   alias ...='cd ../..'
   ```

2. Test your aliases:
   ```bash
   ll
   la
   llt
   ..
   pwd
   ...
   pwd
   ```

3. View all currently defined aliases:
   ```bash
   alias
   ```

4. Create an alias with parameters using a function-like approach:
   ```bash
   alias grep='grep --color=auto'
   ```

5. Test the grep alias:
   ```bash
   grep bash ~/.bashrc
   ```

6. Remove an alias:
   ```bash
   unalias ..
   ..  # Should fail now
   ```

7. Try to view the definition of a command:
   ```bash
   type ll
   type ls
   type cd
   ```

**Questions to answer:**
- What happens to aliases when you close the terminal?
- How can you tell if a command is an alias?
- What's the difference between an alias and a script?

---

### Exercise 6: Modifying .bashrc 

**Objective:** Safely modify your .bashrc file to customize your environment.

**Tasks:**

1. Create a backup of your .bashrc:
   ```bash
   cp ~/.bashrc ~/.bashrc.backup
   ls -l ~/.bashrc*
   ```

2. Open .bashrc with nano:
   ```bash
   nano ~/.bashrc
   ```

3. Scroll to the bottom and add these lines:
   ```bash
   # Custom configurations added [today's date]
   
   # Improved command history
   export HISTSIZE=2000
   export HISTFILESIZE=2000
   export HISTCONTROL=ignoredups:ignorespace
   
   # Helpful aliases
   alias ll='ls -lh --color=auto'
   alias la='ls -A --color=auto'
   alias l='ls -CF --color=auto'
   alias grep='grep --color=auto'
   alias df='df -h'
   alias du='du -h'
   alias mkdir='mkdir -pv'
   
   # Safety aliases
   alias rm='rm -i'
   alias cp='cp -i'
   alias mv='mv -i'
   
   # Navigation aliases
   alias ..='cd ..'
   alias ...='cd ../..'
   alias ....='cd ../../..'
   
   # Custom prompt (optional)
   # PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
   ```

4. Save the file (Ctrl+O, then Enter)

5. Exit nano (Ctrl+X)

6. Source the file to apply changes:
   ```bash
   source ~/.bashrc
   ```

7. Test your new aliases:
   ```bash
   ll
   la
   df
   mkdir test1/test2/test3
   ```

8. Check your history size:
   ```bash
   echo $HISTSIZE
   ```

9. Open a new terminal tab/window and verify the changes persist

10. If something goes wrong, restore from backup:
    ```bash
    cp ~/.bashrc.backup ~/.bashrc
    source ~/.bashrc
    ```

**Questions to answer:**
- Why is it important to create a backup before editing?
- What's the purpose of the HISTCONTROL variable?
- How do safety aliases (rm -i, cp -i, mv -i) help prevent mistakes?

---

## Challenge Section (Homework)

### Part A: Conceptual Questions

Answer the following questions in complete sentences:

1. **Environment Variables vs. Shell Variables**
   - Explain the difference between environment variables and shell variables.
   - When would you use `export` and why?
   - Give three examples of when environment variables are necessary.

2. **Startup File Hierarchy**
   - Describe the difference between a login shell and a non-login shell.
   - Explain why .bashrc is typically sourced from .bash_profile.
   - Why do most users put their customizations in .bashrc rather than .bash_profile?

3. **PATH Variable**
   - Explain what the PATH variable does and why it's important.
   - What would happen if your PATH variable was empty?
   - Why is the order of directories in PATH significant?
   - Is it better to add a new directory at the beginning or end of PATH? Explain your reasoning.

4. **Parent-Child Process Relationships**
   - Why can't a child process modify its parent's environment?
   - Explain what happens to a child process's environment when it terminates.
   - Give a practical example of when temporary environment variables (like `MANWIDTH=75 man ls`) would be useful.

5. **Configuration Best Practices**
   - Why should you add comments to your configuration files?
   - What is the purpose of "uncommenting" a line in a configuration file?
   - Why is it recommended to avoid modifying system-wide configuration files in /etc?

### Part B: Practical Challenges

Complete the following tasks and document your process:

1. **Custom Environment Setup**
   - Create a ~/bin directory for your personal scripts
   - Add this directory to your PATH in .bashrc
   - Write a simple script that displays your current working directory and the number of files in it
   - Make the script executable and test it
   - Document all commands used

2. **History Configuration**
   - Research the following HIST* variables: HISTSIZE, HISTFILESIZE, HISTCONTROL, HISTIGNORE
   - Configure your .bashrc to:
     - Keep 5000 commands in memory
     - Save 10000 commands to the history file
     - Ignore duplicate commands and commands starting with a space
     - Ignore commands like `ls`, `pwd`, and `history`
   - Test your configuration and explain what each setting does

3. **Advanced Aliases**
   - Create aliases for these common tasks:
     - List only directories
     - List files sorted by size
     - List files sorted by modification time
     - Create a backup of a file (e.g., `backup filename` creates filename.bak)
     - Show current disk usage in human-readable format sorted by size
   - Document your aliases and explain how they work

4. **Environment Investigation**
   - Find all variables that contain "PATH" in their name
   - Identify which variables are environment variables vs. shell variables
   - Create a script that displays all your custom environment variables (ones you've added)
   - Explain the purpose of at least 5 variables you found

5. **Startup File Analysis**
   - Document which startup files exist on your system
   - Create a diagram showing the order in which they are read for:
     - Login shell
     - Non-login shell
   - Add echo statements to your startup files to trace execution order
   - Document your findings

6. **Source Command Investigation**
   - Create a file called `myconfig.sh` with some variable assignments and aliases
   - Compare the effects of:
     - Running it as a script: `./myconfig.sh`
     - Sourcing it: `source myconfig.sh`
   - Explain the differences in behavior
   - When would you use each approach?

### Part C: Research Questions

Research and write a short paragraph (3-5 sentences) answering each:

1. **PS1 Variable**
   - What is the PS1 variable used for?
   - Research how to customize your prompt with colors and special information
   - Create a custom prompt that shows username, hostname, and current directory in color

2. **umask Command**
   - What does the umask command do?
   - How does `umask 0002` affect file permissions?
   - Why might you want to set umask in your .bashrc?

3. **EDITOR and VISUAL Variables**
   - What are the EDITOR and VISUAL environment variables?
   - Which programs use these variables?
   - How would you set your preferred text editor system-wide?

4. **Shell Options**
   - Research the `shopt` command
   - Find and explain three useful shell options
   - How do you enable/disable shell options in .bashrc?

5. **Login Shell Emulation**
   - Research the difference between `bash`, `bash -l`, and `bash --login`
   - When would you use each?
   - How can you check if your current shell is a login shell?

### Part D: Advanced Challenge

**Create a Comprehensive Custom Environment**

Design and implement a complete custom bash environment that includes:

1. **Custom Functions** (to be placed in .bashrc):
   - A function to create a directory and immediately cd into it
   - A function to extract various archive formats (tar.gz, zip, etc.)
   - A function to search for files by name in the current directory tree

2. **Informative Prompt**:
   - Shows git branch when in a git repository
   - Uses colors to distinguish different parts
   - Shows exit status of the last command

3. **Productivity Aliases**:
   - At least 10 aliases that would genuinely improve your workflow
   - Document each alias with comments explaining its purpose

4. **Environment Variables**:
   - Set up EDITOR, VISUAL, PAGER appropriately
   - Configure any application-specific variables you use

5. **Organization**:
   - Use comments to divide your .bashrc into sections
   - Consider splitting configurations into separate files and sourcing them

6. **Documentation**:
   - Create a README.md documenting all your customizations
   - Explain your choices and how to use your custom commands

**Deliverables:**
- Your customized .bashrc file
- Any additional configuration files
- README.md with full documentation
- A short video or written guide showing your environment in action

---

## Additional Resources

### Man Pages to Read
```bash
man bash
man environ
man export
```

### Useful Commands for Further Exploration
```bash
env           # Display environment variables
declare       # Declare variables and functions
readonly      # Make variables read-only
unset         # Remove variables or functions
compgen -v    # List all variable names
compgen -a    # List all aliases
```

### Tips for Success

1. **Always backup before modifying**: `cp ~/.bashrc ~/.bashrc.backup`
2. **Test changes incrementally**: Don't add everything at once
3. **Use comments liberally**: Your future self will thank you
4. **Keep it simple**: Start with basic customizations and add complexity gradually
5. **Learn from others**: Look at other users' dotfiles on GitHub for inspiration
6. **Document your changes**: Keep notes on what you changed and why

### Common Pitfalls to Avoid

1. **Syntax errors in .bashrc**: These can prevent your shell from starting properly
2. **Circular dependencies**: Don't source files that source each other
3. **Overriding important commands**: Be careful when creating aliases for system commands
4. **Forgetting to export**: Environment variables need to be exported to be inherited
5. **Not testing in a new shell**: Always test your changes in a fresh shell session

---

## Assessment Checklist

Students should be able to:

- [ ] Explain what the shell environment is and why it's important
- [ ] Use `printenv`, `set`, and `echo` to view environment variables
- [ ] Distinguish between environment variables and shell variables
- [ ] Understand the difference between login and non-login shells
- [ ] Identify and locate bash startup files on their system
- [ ] Explain the order in which startup files are read
- [ ] Understand parent-child process relationships and environment inheritance
- [ ] Modify the PATH variable temporarily and permanently
- [ ] Create and use aliases effectively
- [ ] Safely edit the .bashrc file
- [ ] Use the `source` command to reload configuration files
- [ ] Add comments to configuration files
- [ ] Export variables to make them available to child processes
- [ ] Create a backup before modifying important files
- [ ] Troubleshoot basic environment configuration issues

