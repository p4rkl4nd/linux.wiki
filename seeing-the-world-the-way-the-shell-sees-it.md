# Chapter 7: Seeing the World as the Shell Sees It

## Learning Objectives

By the end of this chapter, students will be able to:
- Understand how the shell processes commands before execution
- Use expansion techniques to manipulate text and filenames
- Apply pathname expansion with wildcards and glob patterns
- Perform arithmetic operations using arithmetic expansion
- Control brace expansion for generating sequences and patterns
- Distinguish between different types of shell expansions
- Quote and escape characters to control expansion behavior

---

## Core Concepts

### Expansion Overview

**What is Expansion?**
- The process by which the shell transforms commands before execution
- The shell examines the command line and expands certain tokens
- Understanding expansion is key to shell mastery
- Multiple types of expansion occur in a specific order

**Why Expansion Matters**
- Enables powerful pattern matching and text manipulation
- Reduces repetitive typing through clever shortcuts
- Foundation for shell scripting and automation
- Makes the command line more efficient and expressive

### Echo Command

The `echo` command displays text and is perfect for demonstrating expansions:

```bash
echo This is a test
echo *                  # Shows pathname expansion
echo ~                  # Shows tilde expansion
echo $((2 + 2))        # Shows arithmetic expansion
```

**Key Characteristics:**
- Simple built-in command that prints arguments
- Useful for testing and understanding expansions
- Can display variable values and special characters
- Essential debugging tool for shell scripts

---

## Types of Expansion

### Pathname Expansion (Wildcards/Globbing)

**Basic Wildcards**
- `*` - Matches any characters
  ```bash
  ls *.txt                # All files ending in .txt
  ls D*                   # All files starting with D
  ls *s                   # All files ending with s
  ```

- `?` - Matches any single character
  ```bash
  ls ?.txt                # Single character + .txt
  ls Data???              # Data + exactly 3 chars
  ```

- `[characters]` - Matches any character in the set
  ```bash
  ls [abc]*               # Starts with a, b, or c
  ls *[0-9]*              # Contains a digit
  ls [[:upper:]]*         # Starts with uppercase
  ```

**Character Classes**
- `[[:alnum:]]` - Alphanumeric characters
- `[[:alpha:]]` - Alphabetic characters
- `[[:digit:]]` - Digits
- `[[:lower:]]` - Lowercase letters
- `[[:upper:]]` - Uppercase letters

**Important Notes:**
- Wildcards never match hidden files (starting with .)
- Use `.*` to match hidden files explicitly
- Pattern must match at least one file or remains unexpanded
- Case-sensitive by default

### Tilde Expansion

**Home Directory Shortcuts**
```bash
echo ~                  # Current user's home directory
echo ~/Documents        # Home directory + subdirectory
echo ~username          # Another user's home directory
```

**When to Use:**
- Accessing your home directory from anywhere
- Portable scripts that work for different users
- Referencing other users' home directories

### Arithmetic Expansion

**Basic Syntax**
```bash
echo $((expression))
```

**Arithmetic Operators**
```bash
echo $((2 + 2))         # Addition: 4
echo $((5 * 3))         # Multiplication: 15
echo $((10 / 3))        # Integer division: 3
echo $((10 % 3))        # Modulo (remainder): 1
echo $((5 ** 2))        # Exponentiation: 25
```

**Using Variables**
```bash
x=5
y=3
echo $((x + y))         # 8
echo $((x * y))         # 15
```

**Nested Expressions**
```bash
echo $(((5 ** 2) * 3))  # (25 * 3) = 75
echo $((100 / (5 + 5))) # 100 / 10 = 10
```

**Limitations:**
- Only supports integers (no floating-point)
- For complex math, use `bc` or other tools
- Integer division truncates decimals

### Brace Expansion

**Basic Patterns**
```bash
echo Front-{A,B,C}-Back
# Output: Front-A-Back Front-B-Back Front-C-Back

echo Number_{1..5}
# Output: Number_1 Number_2 Number_3 Number_4 Number_5

echo {Z..A}
# Output: Z Y X W V U T S R Q P O N M L K J I H G F E D C B A
```

**Practical Applications**
```bash
mkdir {2024..2027}-{01..12}    # Create year-month directories
echo file_{a..c}.{txt,pdf}     # Multiple extensions
cp file.txt{,.backup}          # Quick backup: file.txt file.txt.backup
```

**Nesting Braces**
```bash
echo {A{1,2},B{3,4}}
# Output: A1 A2 B3 B4
```

**Important Notes:**
- Brace expansion occurs before any other expansion
- Cannot use variables inside braces (they don't expand)
- No spaces allowed inside braces (unless quoted)

### Parameter Expansion

**Basic Form**
```bash
echo $USER              # Display username
echo $HOME              # Display home directory
echo $PATH              # Display search path
```

**Showing Available Variables**
```bash
printenv                # List all environment variables
set                     # List all shell variables
```

**Key Environment Variables:**
- `$USER` - Current username
- `$HOME` - Home directory path
- `$SHELL` - Current shell program
- `$PATH` - Command search path

### Command Substitution

**Two Syntaxes**
```bash
echo $(ls)              # Modern syntax (preferred)
echo `ls`               # Old syntax (backticks)
```

**How It Works:**
- Shell executes the command inside
- Replaces the substitution with the command's output
- Output becomes part of the command line

**Practical Examples**
```bash
echo "Today is $(date)"
ls -l $(which bash)
file $(which ls)
```

**Nesting Command Substitution**
```bash
echo "Editing $(basename $(which vi))"
```

---

## Quoting and Escaping

### The Need for Quoting

**Word Splitting Problem**
```bash
echo This   is   a    test        # Multiple spaces become one
echo "This   is   a    test"      # Preserves spacing
```

**Controlling Expansion**
- Double quotes: suppress some expansions
- Single quotes: suppress all expansions
- Backslash: escape single characters

### Double Quotes

**What Gets Suppressed:**
- Word splitting
- Pathname expansion
- Brace expansion

**What Still Works:**
- Parameter expansion: `$USER`
- Arithmetic expansion: `$((2+2))`
- Command substitution: `$(command)`

**Examples:**
```bash
echo "The balance for $USER is: $5.00"
echo "I am $(whoami)"
echo "Working directory: $PWD"
```

### Single Quotes

**Total Suppression:**
```bash
echo 'The balance for $USER is: $5.00'
# Output: The balance for $USER is: $5.00

echo '$((2+2))'
# Output: $((2+2))
```

**When to Use:**
- When you want literal text with special characters
- Preventing all expansion and interpretation
- Protecting strings in scripts

### Escaping Characters

**Backslash Usage**
```bash
echo "The cost is \$5.00"       # Escape dollar sign
echo "Line 1\nLine 2"           # Newline (with echo -e)
echo "\\"                       # Literal backslash
```

**Common Escape Sequences** (with `echo -e`):
- `\n` - Newline
- `\t` - Tab
- `\\` - Backslash
- `\"` - Double quote

**Escaping in Filenames**
```bash
touch "two words.txt"           # Method 1: quotes
touch two\ words.txt            # Method 2: backslash
```

---

## Expansion Order

The shell performs expansions in this sequence:

1. **Brace expansion**
2. **Tilde expansion**
3. **Parameter expansion**
4. **Command substitution**
5. **Arithmetic expansion**
6. **Word splitting**
7. **Pathname expansion**

Understanding this order helps predict command behavior and debug issues.

---

## Key Takeaways

**Essential Skills:**
- Master pathname expansion for efficient file operations
- Use arithmetic expansion for calculations in scripts
- Apply brace expansion to generate sequences quickly
- Control expansion behavior with proper quoting
- Understand when expansion occurs and in what order

**Best Practices:**
- Use double quotes around variable expansions
- Prefer `$(command)` over backticks for command substitution
- Test expansion behavior with `echo` before using in commands
- Be aware of word splitting and pathname expansion
- Quote strings containing special characters

**Common Pitfalls:**
- Forgetting to quote variables with spaces
- Confusing single and double quote behavior
- Not escaping special characters when needed
- Unexpected pathname expansion matches
- Arithmetic expansion with floating-point expectations

---

## Summary

Chapter 7 reveals how the shell transforms command lines before execution through various expansion mechanisms. Understanding expansion is fundamental to shell mastery—it enables powerful pattern matching, text manipulation, and automation. The key is knowing which expansion type to use, when expansion occurs, and how to control it through quoting and escaping. These concepts form the foundation for effective shell scripting and command-line productivity.