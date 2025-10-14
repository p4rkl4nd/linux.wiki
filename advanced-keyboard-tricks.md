# Chapter 8: Advanced Keyboard Tricks

## Learning Objectives

By the end of this chapter, students will be able to:
- Use command line editing shortcuts to navigate and modify commands efficiently
- Navigate the command line using cursor movement keys
- Cut, copy, and paste text on the command line (killing and yanking)
- Leverage tab completion to reduce typing
- Search and reuse commands from command history
- Apply history expansion techniques
- Maximize productivity by minimizing keystrokes
- Never have to reach for the mouse while working in the shell

---

## Philosophy of Command Line Efficiency

### The Unix Way: Productive Laziness

**Core Principles:**
- Do the most work with the fewest keystrokes
- Keep fingers on the keyboard, away from the mouse
- Short command names (cp, ls, mv, rm) for speed
- Powerful editing features to correct mistakes quickly
- Extensive command history to avoid retyping

**Why This Matters:**
- Professional system administrators execute hundreds of commands daily
- Small efficiency gains compound over time
- Fast command line navigation enables rapid problem-solving
- Muscle memory for shortcuts dramatically increases productivity
- The keyboard is faster than the mouse for text-based tasks

### The Readline Library

**What is Readline?**
- A shared library used by bash and other programs
- Implements sophisticated command line editing capabilities
- Provides consistent editing experience across applications
- Originally inspired by emacs text editor
- Highly customizable (though we'll focus on defaults)

**Key Insight:**
These keyboard shortcuts work in many programs beyond bash, including the MySQL client, Python interpreter, and other readline-aware applications.

---

## Command Line Editing

### Cursor Movement

Moving the cursor efficiently is fundamental to command line editing.

**Basic Cursor Movement**

| Key | Action |
|-----|--------|
| `Ctrl-a` | Move to beginning of line |
| `Ctrl-e` | Move to end of line |
| `Ctrl-f` | Move forward one character (same as →) |
| `Ctrl-b` | Move backward one character (same as ←) |
| `Ctrl-l` | Clear screen, cursor to top-left |

**Word-Based Movement**

| Key | Action |
|-----|--------|
| `Alt-f` | Move forward one word |
| `Alt-b` | Move backward one word |

**Practice Example:**
```bash
# Type this command but DON'T press Enter
ls -lh /usr/local/bin/some-long-filename

# Now practice moving around:
# Ctrl-a  → jump to start
# Ctrl-e  → jump to end
# Alt-b   → move back by words
# Alt-f   → move forward by words
```

**Why Learn These?**
- Arrow keys require hand movement away from home row
- Ctrl and Alt combinations keep hands positioned for typing
- Word movements are faster for long commands
- Essential for editing complex pipelines and scripts

### Modifying Text

Once the cursor is positioned, you need to edit the text efficiently.

**Character and Word Editing**

| Key | Action |
|-----|--------|
| `Ctrl-d` | Delete character at cursor |
| `Ctrl-t` | Transpose (swap) character at cursor with previous |
| `Alt-t` | Transpose word at cursor with previous word |
| `Alt-l` | Convert characters from cursor to end of word to lowercase |
| `Alt-u` | Convert characters from cursor to end of word to uppercase |

**Practical Examples:**
```bash
# Fix a typo by transposing
# If you typed: sl -l
# Press Ctrl-t to swap s and l → ls -l

# Change case quickly
# Type: mkdri test
# Alt-b to move back, Ctrl-t to transpose
```

**Common Use Cases:**
- Fixing transposition errors (very common typing mistake)
- Adjusting case for commands or filenames
- Quick corrections without deleting and retyping

### Cutting and Pasting (Killing and Yanking)

Readline uses distinctive terminology: "killing" means cutting, "yanking" means pasting. Cut text goes into a buffer called the **kill-ring**.

**Kill Commands**

| Key | Action |
|-----|--------|
| `Ctrl-k` | Kill from cursor to end of line |
| `Ctrl-u` | Kill from cursor to beginning of line |
| `Alt-d` | Kill from cursor to end of current word |
| `Alt-Backspace` | Kill from cursor to beginning of word |
| `Ctrl-y` | Yank (paste) most recently killed text |

**Advanced Technique:**
The kill-ring stores multiple killed items. After yanking with `Ctrl-y`, you can press `Alt-y` repeatedly to cycle through previous kills.

**Practical Workflow:**
```bash
# Start typing a long command
git commit -m "Added new feature to handle user authentication"

# Realize you need to run git add first
# Ctrl-u to kill entire line (saves it)
# Type: git add .
# Press Enter
# Ctrl-y to yank back the commit command
# Press Enter
```

**Why This Works:**
- Killed text acts as a clipboard
- Multiple killed items preserved in kill-ring
- Fast command reorganization
- Much faster than selecting with mouse

### The Meta Key (Historical Note)

**Understanding Meta:**
- In documentation, you'll see references to the "Meta" key
- On modern keyboards: **Meta = Alt**
- Historical: In early Unix terminals, Meta was a separate key
- Alternative: Press and release `Esc`, then press the next key
- Example: `Alt-f` is the same as `Esc` then `f`

**Why This Matters:**
- Some environments capture Alt for other purposes
- Virtual machines may intercept Alt key combinations
- Using Esc provides a reliable alternative
- Important for understanding older documentation

---

## Completion

Tab completion is one of the most powerful time-saving features in bash.

### Basic Completion

**How It Works:**
1. Type the beginning of a filename, command, or path
2. Press `Tab`
3. Shell completes the rest (if unambiguous)
4. If ambiguous, press `Tab` twice to see options

**Example Session:**
```bash
[me@linuxbox ~]$ ls
Desktop  Documents  Downloads  Music  Pictures  Videos

# Type: ls Do
# Press Tab
[me@linuxbox ~]$ ls Documents/

# Type: ls D
# Press Tab (nothing happens - ambiguous)
# Press Tab again
Desktop/  Documents/  Downloads/
```

**Completion Works On:**
- **Filenames and paths** (most common)
- **Commands** (when word is first on line)
- **Variables** (when word starts with `$`)
- **Usernames** (when word starts with `~`)
- **Hostnames** (when word starts with `@`)

### Completion Commands

| Key | Action |
|-----|--------|
| `Tab` | Attempt completion |
| `Tab Tab` | Show all possible completions |
| `Alt-?` | Display list of possible completions |
| `Alt-*` | Insert all possible completions |

### Practical Completion Examples

**Command Completion:**
```bash
# Type: chm
# Press Tab
[me@linuxbox ~]$ chmod    # Completed!
```

**Path Completion:**
```bash
# Type: cd /usr/lo
# Press Tab
[me@linuxbox ~]$ cd /usr/local/
```

**Variable Completion:**
```bash
# Type: echo $HO
# Press Tab
[me@linuxbox ~]$ echo $HOME
```

**Username Completion:**
```bash
# Type: cd ~roo
# Press Tab
[me@linuxbox ~]$ cd ~root/
```

### Programmable Completion

**Advanced Feature:**
Modern bash allows distribution providers to add custom completion rules for specific commands. For example:
- Completing `apt-get` commands shows available packages
- `git` completion knows branch names and subcommands
- `ssh` completion can suggest known hosts

**Check If Available:**
```bash
# View completion functions
set | less
# Search for patterns like "_git" or "_apt"
```

**Note:** Not all distributions enable this by default, but it's very useful when available.

---

## Using Command History

Bash maintains a history of commands, typically the last 1000, stored in `~/.bash_history`.

### Viewing History

**Basic History Commands:**
```bash
# Display entire history
history

# View history with less for easier navigation
history | less

# Show last 20 commands
history | tail -n 20

# Search history for specific commands
history | grep "git commit"
```

**History Output Format:**
```bash
[me@linuxbox ~]$ history | tail -n 5
  996  ls -l /usr/bin
  997  cd Documents
  998  vim notes.txt
  999  git status
 1000  history | tail -n 5
```

The number at the beginning is the history line number, used for history expansion.

### Searching History

**Incremental Search (Most Useful):**

1. Press `Ctrl-r` to enter reverse incremental search
2. Type characters to search for
3. Matching commands appear as you type
4. Press `Enter` to execute found command
5. Press `Ctrl-j` to copy command to line for editing

**Search Example:**
```bash
[me@linuxbox ~]$ 
# Press Ctrl-r
(reverse-i-search)`': 

# Start typing
(reverse-i-search)`git`: git commit -m "Updated README"

# Press Ctrl-r again to find previous matches
(reverse-i-search)`git`: git push origin main

# Press Enter to execute, or Ctrl-j to edit
```

**Search Navigation:**

| Key | Action |
|-----|--------|
| `Ctrl-r` | Start reverse search / Find next match |
| `Ctrl-s` | Forward search (may need `stty -ixon` first) |
| `Ctrl-g` | Cancel search, return to prompt |
| `Ctrl-j` | Copy found command to line (don't execute) |
| `Enter` | Execute found command |

### History Navigation Commands

| Key | Action |
|-----|--------|
| `Ctrl-p` | Previous command (same as ↑) |
| `Ctrl-n` | Next command (same as ↓) |
| `Alt-<` | Move to beginning (oldest) of history |
| `Alt->` | Move to end (newest) of history |
| `Ctrl-o` | Execute current history item, advance to next |

**Ctrl-o Workflow:**
Execute a sequence of commands from history one by one. Useful for repeating a series of steps.

### History Expansion

History expansion uses the `!` character to recall and modify previous commands.

**Basic History Expansion:**

| Syntax | Action |
|--------|--------|
| `!!` | Repeat last command |
| `!number` | Repeat command number from history |
| `!string` | Repeat last command starting with string |
| `!?string` | Repeat last command containing string |

**Practical Examples:**

```bash
# Forgot sudo
[me@linuxbox ~]$ apt-get update
Permission denied

[me@linuxbox ~]$ sudo !!
# Expands to: sudo apt-get update

# Execute command #88 from history
[me@linuxbox ~]$ !88

# Repeat last ls command
[me@linuxbox ~]$ !ls
# Finds last command starting with "ls"

# Find command containing "bin"
[me@linuxbox ~]$ !?bin
# Finds last command containing "bin"
```

**Safety Feature:**
```bash
# Preview expansion without executing
[me@linuxbox ~]$ !ls:p
ls -l /usr/bin > ls-output.txt

# Now it's in history, execute with !!
[me@linuxbox ~]$ !!
```

The `:p` modifier prints the expansion instead of executing it, adding it to history for verification.

**Warning:**
Be cautious with `!string` and `!?string` — they execute the first match without confirmation. Always verify history contents or use `:p` first.

---

## Additional Tools

### clear Command

**Purpose:** Clear the terminal screen

```bash
clear
# Or use keyboard shortcut: Ctrl-l
```

Both do the same thing — clear the screen and move cursor to top-left. `Ctrl-l` is faster since you don't have to type a command.

### script Command

**Purpose:** Record an entire shell session to a file

**Basic Usage:**
```bash
# Start recording
script [filename]

# If no filename given, saves to "typescript"
script

# Do your work...
# Commands and output are recorded

# Exit recording
exit
```

**Practical Applications:**
- Document problem-solving steps
- Create tutorials showing command sequences
- Record system administration procedures
- Capture output from long-running processes

**Example:**
```bash
[me@linuxbox ~]$ script session.log
Script started, file is session.log

[me@linuxbox ~]$ ls -l
[me@linuxbox ~]$ cd Documents
[me@linuxbox ~]$ pwd

[me@linuxbox ~]$ exit
Script done, file is session.log

# View the recorded session
[me@linuxbox ~]$ cat session.log
```

---

## Productivity Tips and Best Practices

### Essential Shortcuts to Master

**Start With These:**
1. `Ctrl-r` — Incremental search (most useful)
2. `Ctrl-a` / `Ctrl-e` — Jump to line start/end
3. `Tab` — Completion (use constantly)
4. `Ctrl-u` / `Ctrl-k` — Kill line portions
5. `Ctrl-y` — Yank killed text

**Add Later:**
6. `Alt-f` / `Alt-b` — Word movement
7. `Ctrl-l` — Clear screen
8. `Alt-d` — Kill word forward
9. History expansion (`!!`, `!$`)

### Common Workflows

**Fixing Mistakes:**
```bash
# Typo in long command
sudo apt-get intall package-name
# Alt-b Alt-b to go back
# Ctrl-t to transpose "intall" → "install"
```

**Reusing Parts of Commands:**
```bash
# Last command's last argument
ls /usr/local/bin
cd !$    # !$ expands to /usr/local/bin
```

**Command Building:**
```bash
# Test a command
ls -l /var/log

# Add to it with Ctrl-r
# Search for "ls -l"
# Ctrl-j to edit
# Add: | grep error
```

### Avoiding Common Pitfalls

**GUI Key Conflicts:**
- Some desktop environments capture Alt key combinations
- Use Esc as alternative to Alt
- Work in virtual console (Ctrl-Alt-F1 through F6) for guarantee

**Terminal Emulator Issues:**
- `Ctrl-s` may freeze terminal (XON/XOFF flow control)
- Use `Ctrl-q` to unfreeze
- Disable with: `stty -ixon`

**History Expansion Surprises:**
- `!string` executes immediately without confirmation
- Use `:p` modifier to preview first
- Be careful with `!` in quoted strings (may expand unexpectedly)

---

## Summary

Chapter 8 introduces powerful keyboard techniques that dramatically improve command line efficiency. The key skills are:

**Command Line Editing:**
- Navigate efficiently with Ctrl and Alt shortcuts
- Edit text without reaching for arrow keys or mouse
- Kill and yank text for fast reorganization

**Completion:**
- Use Tab completion religiously to reduce typing
- Understand what can be completed (files, commands, variables, users, hosts)
- Double-Tab to see options when ambiguous

**History:**
- Search history with `Ctrl-r` for frequently used commands
- Use history expansion (`!!`, `!n`, `!string`) carefully
- Record sessions with `script` for documentation

**Philosophy:**
These techniques embody the Unix philosophy of efficiency — maximum productivity with minimum keystrokes. Master the basics first (`Ctrl-r`, `Ctrl-a/e`, `Tab`), then gradually add more shortcuts to your repertoire. The investment in learning these shortcuts pays dividends every day on the command line.

**Practice Strategy:**
Pick 3-5 shortcuts to focus on this week. Use them consciously until they become automatic. Then add more. Within a month, you'll be navigating the command line with remarkable speed and efficiency.