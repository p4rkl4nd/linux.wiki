# Chapter 27: Flow Control – Branching with if

---

## OUTLINE

### Introduction to Flow Control

Flow control allows programs to make decisions and execute different code paths based on conditions. The `if` statement is the fundamental branching mechanism in shell scripting, enabling scripts to adapt their behavior based on test results.

**Key Concept:** Branching means changing the direction of program execution based on the results of a test or condition.

**Pseudocode Example:**
```
X = 5
If X = 5, then:
    Say "X equals 5."
Otherwise:
    Say "X does not equal 5."
```

---

### 1. The if Statement

#### 1.1 Basic Syntax

```bash
if commands; then
    commands
[elif commands; then
    commands...]
[else
    commands]
fi
```

**Components:**
- `if` - Begins the conditional
- `commands` - Commands whose exit status is tested
- `then` - Begins the code block executed if test succeeds
- `elif` - Optional "else if" for additional tests
- `else` - Optional block executed if all tests fail
- `fi` - Ends the if statement (if spelled backwards)

#### 1.2 Simple if Example

```bash
#!/bin/bash
x=5
if [ "$x" -eq 5 ]; then
    echo "x equals 5."
else
    echo "x does not equal 5."
fi
```

**Command line version:**
```bash
x=5
if [ "$x" -eq 5 ]; then echo "equals 5"; else echo "does not equal 5"; fi
```

#### 1.3 if with elif

```bash
#!/bin/bash
ANSWER="maybe"

if [ "$ANSWER" == "yes" ]; then
    echo "The answer is YES."
elif [ "$ANSWER" == "no" ]; then
    echo "The answer is NO."
elif [ "$ANSWER" == "maybe" ]; then
    echo "The answer is MAYBE."
else
    echo "The answer is UNKNOWN."
fi
```

---

### 2. Exit Status

#### 2.1 Understanding Exit Status

Every command returns an **exit status** (0-255) when it terminates:
- **0** = Success
- **Non-zero** = Failure

The `if` statement evaluates the exit status of commands to determine which branch to execute.

#### 2.2 Checking Exit Status with $?

```bash
# Successful command
ls -d /usr/bin
echo $?    # Output: 0

# Failed command
ls -d /nonexistent
echo $?    # Output: 2 (or other non-zero value)
```

#### 2.3 The true and false Commands

```bash
# true always succeeds (exit status 0)
true
echo $?    # Output: 0

# false always fails (exit status 1)
false
echo $?    # Output: 1
```

#### 2.4 Using true and false with if

```bash
if true; then echo "It's true."; fi
# Output: It's true.

if false; then echo "It's true."; fi
# Output: (nothing - condition failed)
```

#### 2.5 Multiple Commands in Condition

When multiple commands follow `if`, the **last command's** exit status is evaluated:

```bash
if false; true; then echo "It's true."; fi
# Output: It's true. (true was last)

if true; false; then echo "It's true."; fi
# Output: (nothing - false was last)
```

---

### 3. The test Command

#### 3.1 Two Equivalent Forms

**Traditional form:**
```bash
test expression
```

**Bracket form (more common):**
```bash
[ expression ]
```

**Important:** Both `test` and `[` are actual commands. The `]` is required as the final argument to `[`.

**Example:**
```bash
# These are equivalent
test -e /etc/passwd
[ -e /etc/passwd ]
```

---

### 4. File Expressions

File test expressions check the status and attributes of files.

#### 4.1 Common File Tests

| Expression | True If... |
|------------|------------|
| `-e file` | File exists |
| `-f file` | File exists and is a regular file |
| `-d file` | File exists and is a directory |
| `-r file` | File exists and is readable |
| `-w file` | File exists and is writable |
| `-x file` | File exists and is executable |
| `-s file` | File exists and has length > 0 |
| `-L file` | File exists and is a symbolic link |
| `-b file` | File exists and is a block device |
| `-c file` | File exists and is a character device |

#### 4.2 File Comparison Tests

| Expression | True If... |
|------------|------------|
| `file1 -ef file2` | Files have same inode (hard link) |
| `file1 -nt file2` | file1 is newer than file2 |
| `file1 -ot file2` | file1 is older than file2 |

#### 4.3 File Test Example Script

```bash
#!/bin/bash
# test-file: Evaluate the status of a file

FILE=~/.bashrc

if [ -e "$FILE" ]; then
    if [ -f "$FILE" ]; then
        echo "$FILE is a regular file."
    fi
    if [ -d "$FILE" ]; then
        echo "$FILE is a directory."
    fi
    if [ -r "$FILE" ]; then
        echo "$FILE is readable."
    fi
    if [ -w "$FILE" ]; then
        echo "$FILE is writable."
    fi
    if [ -x "$FILE" ]; then
        echo "$FILE is executable/searchable."
    fi
else
    echo "$FILE does not exist"
    exit 1
fi
```

#### 4.4 Important Notes on File Tests

**Always quote variables:**
```bash
# Good - handles empty or whitespace values
if [ -e "$FILE" ]; then

# Bad - fails if FILE is empty
if [ -e $FILE ]; then
```

---

### 5. String Expressions

String expressions evaluate and compare strings.

#### 5.1 String Test Operators

| Expression | True If... |
|------------|------------|
| `string` | String is not null |
| `-n string` | String length > 0 |
| `-z string` | String length = 0 (empty) |
| `string1 = string2` | Strings are equal |
| `string1 == string2` | Strings are equal (bash preferred) |
| `string1 != string2` | Strings are not equal |
| `string1 > string2` | string1 sorts after string2 |
| `string1 < string2` | string1 sorts before string2 |

#### 5.2 String Test Example

```bash
#!/bin/bash
# test-string: evaluate the value of a string

ANSWER="maybe"

if [ -z "$ANSWER" ]; then
    echo "There is no answer." >&2
    exit 1
fi

if [ "$ANSWER" == "yes" ]; then
    echo "The answer is YES."
elif [ "$ANSWER" == "no" ]; then
    echo "The answer is NO."
elif [ "$ANSWER" == "maybe" ]; then
    echo "The answer is MAYBE."
else
    echo "The answer is UNKNOWN."
fi
```

#### 5.3 Warning About < and > Operators

The `<` and `>` operators must be escaped or quoted when used with `test` or `[`:

```bash
# Wrong - creates/truncates files!
if [ "apple" < "banana" ]; then

# Correct - escape the operator
if [ "apple" \< "banana" ]; then

# Or use [[ ]] which doesn't require escaping
if [[ "apple" < "banana" ]]; then
```

---

### 6. Integer Expressions

Integer expressions compare numeric values.

#### 6.1 Integer Comparison Operators

| Expression | True If... |
|------------|------------|
| `int1 -eq int2` | int1 equals int2 |
| `int1 -ne int2` | int1 not equal to int2 |
| `int1 -lt int2` | int1 less than int2 |
| `int1 -le int2` | int1 less than or equal to int2 |
| `int1 -gt int2` | int1 greater than int2 |
| `int1 -ge int2` | int1 greater than or equal to int2 |

#### 6.2 Integer Test Example

```bash
#!/bin/bash
# test-integer: evaluate the value of an integer

INT=-5

if [ -z "$INT" ]; then
    echo "INT is empty." >&2
    exit 1
fi

if [ "$INT" -eq 0 ]; then
    echo "INT is zero."
else
    if [ "$INT" -lt 0 ]; then
        echo "INT is negative."
    else
        echo "INT is positive."
    fi
    if [ $((INT % 2)) -eq 0 ]; then
        echo "INT is even."
    else
        echo "INT is odd."
    fi
fi
```

---

### 7. Modern Test: [[ ]]

#### 7.1 Enhanced Test Command

The `[[ ]]` compound command is a bash-specific enhanced version of `test`:

```bash
[[ expression ]]
```

**Advantages over `[ ]`:**
- Supports pattern matching with `==`
- Supports regular expressions with `=~`
- No need to escape `<` and `>`
- More intuitive string handling

#### 7.2 Regular Expression Matching

```bash
[[ string =~ regex ]]
```

**Example - Validating an integer:**
```bash
#!/bin/bash
INT=-5

if [[ "$INT" =~ ^-?[0-9]+$ ]]; then
    echo "INT is a valid integer."
else
    echo "INT is not an integer." >&2
    exit 1
fi
```

**Regex breakdown:** `^-?[0-9]+$`
- `^` - Start of string
- `-?` - Optional minus sign
- `[0-9]+` - One or more digits
- `$` - End of string

#### 7.3 Pattern Matching with ==

```bash
FILE="foo.bar"
if [[ $FILE == foo.* ]]; then
    echo "$FILE matches pattern 'foo.*'"
fi
```

This uses glob-style pattern matching (like pathname expansion).

---

### 8. Arithmetic Test: (( ))

#### 8.1 Integer Arithmetic Evaluation

The `(( ))` compound command performs arithmetic evaluation:

```bash
((expression))
```

**Returns:**
- 0 (true) if result is non-zero
- 1 (false) if result is zero

#### 8.2 Using (( )) for Tests

```bash
if ((1)); then echo "True"; fi    # True (1 is non-zero)
if ((0)); then echo "True"; fi    # False (0)
```

#### 8.3 Natural Comparison Operators

Inside `(( ))`, use familiar operators:

```bash
#!/bin/bash
INT=5

if ((INT == 0)); then
    echo "INT is zero."
elif ((INT < 0)); then
    echo "INT is negative."
else
    echo "INT is positive."
fi

if ((INT % 2 == 0)); then
    echo "INT is even."
else
    echo "INT is odd."
fi
```

**Note:** Variables don't need `$` inside `(( ))`:
```bash
((INT == 5))    # Works without $
(($INT == 5))   # Also works
```

---

### 9. Combining Expressions

#### 9.1 Logical Operators

| Operation | test / [ ] | [[ ]] and (( )) |
|-----------|------------|-----------------|
| AND | `-a` | `&&` |
| OR | `-o` | `\|\|` |
| NOT | `!` | `!` |

#### 9.2 AND Examples

```bash
#!/bin/bash
MIN_VAL=1
MAX_VAL=100
INT=50

# Using [[ ]] with &&
if [[ "$INT" -ge "$MIN_VAL" && "$INT" -le "$MAX_VAL" ]]; then
    echo "$INT is within $MIN_VAL to $MAX_VAL."
fi

# Using [ ] with -a
if [ "$INT" -ge "$MIN_VAL" -a "$INT" -le "$MAX_VAL" ]; then
    echo "$INT is within $MIN_VAL to $MAX_VAL."
fi
```

#### 9.3 OR Examples

```bash
# Check if value is outside range
if [[ "$INT" -lt "$MIN_VAL" || "$INT" -gt "$MAX_VAL" ]]; then
    echo "$INT is outside the range."
fi
```

#### 9.4 NOT (Negation) Examples

```bash
# Negate entire expression with grouping
if [[ ! ("$INT" -ge "$MIN_VAL" && "$INT" -le "$MAX_VAL") ]]; then
    echo "$INT is outside $MIN_VAL to $MAX_VAL."
fi

# With [ ] - must escape parentheses
if [ ! \( "$INT" -ge "$MIN_VAL" -a "$INT" -le "$MAX_VAL" \) ]; then
    echo "$INT is outside $MIN_VAL to $MAX_VAL."
fi
```

---

### 10. Control Operators: && and ||

#### 10.1 Short-Circuit Evaluation

Control operators provide an alternative way to branch:

**AND (&&):** Execute second command only if first succeeds
```bash
command1 && command2
```

**OR (||):** Execute second command only if first fails
```bash
command1 || command2
```

#### 10.2 Practical Examples

**Create directory and cd into it:**
```bash
mkdir temp && cd temp
```

**Create directory if it doesn't exist:**
```bash
[[ -d temp ]] || mkdir temp
```

**Exit if required directory doesn't exist:**
```bash
[ -d temp ] || exit 1
```

#### 10.3 Combining && and ||

```bash
# Create directory or exit with error
mkdir mydir && echo "Created" || echo "Failed" >&2
```

#### 10.4 Group Commands

Use braces to execute multiple commands:
```bash
{ true && echo "true"; } && { false || echo "false"; }
```

---

### 11. Practical Application: User Permission Check

Using `if` to adapt script behavior based on user privileges:

```bash
report_home_space () {
    if [[ "$(id -u)" -eq 0 ]]; then
        cat << _EOF_
        <h2>Home Space Utilization (All Users)</h2>
        <pre>$(du -sh /home/*)</pre>
_EOF_
    else
        cat << _EOF_
        <h2>Home Space Utilization ($USER)</h2>
        <pre>$(du -sh $HOME)</pre>
_EOF_
    fi
    return
}
```

**Explanation:**
- `id -u` returns the numeric user ID
- Root user always has ID 0
- Regular users have ID > 0

---

### 12. Best Practices Summary

1. **Always quote variables** in test expressions
2. **Use `[[ ]]`** for modern scripts (more features, safer)
3. **Use `(( ))`** for integer comparisons (natural syntax)
4. **Send error messages** to stderr with `>&2`
5. **Return appropriate exit codes** (0 for success)
6. **Check for empty values** before testing content
7. **Use meaningful variable names** for readability

---

## EXERCISES (90-minute lab)

### Setup 

1. Create working directory:
   ```bash
   mkdir -p ~/if_lab
   cd ~/if_lab
   ```

2. Ensure ~/bin is in PATH:
   ```bash
   mkdir -p ~/bin
   echo $PATH | grep ~/bin || echo 'export PATH=~/bin:"$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

---

### Exercise 1: Basic if Statements 

**Objective:** Understand basic if/else branching.

**Tasks:**

1. Create a simple number checker:
   ```bash
   vim ~/bin/number_check
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Basic if/else demonstration
   
   number=10
   
   if [ "$number" -gt 5 ]; then
       echo "$number is greater than 5"
   else
       echo "$number is not greater than 5"
   fi
   ```

3. Make executable and test:
   ```bash
   chmod 755 ~/bin/number_check
   number_check
   ```

4. Modify to use elif:
   ```bash
   #!/bin/bash
   number=10
   
   if [ "$number" -lt 0 ]; then
       echo "$number is negative"
   elif [ "$number" -eq 0 ]; then
       echo "$number is zero"
   elif [ "$number" -lt 10 ]; then
       echo "$number is between 1 and 9"
   else
       echo "$number is 10 or greater"
   fi
   ```

5. Test with different values by changing `number=`.

**Questions to answer:**
- What does `fi` signify?
- Can you have multiple elif statements?
- What happens if no condition matches and there's no else?

---

### Exercise 2: Exit Status 

**Objective:** Understand how exit status works with if.

**Tasks:**

1. Test exit status directly:
   ```bash
   ls /etc/passwd
   echo "Exit status: $?"
   
   ls /nonexistent_file
   echo "Exit status: $?"
   ```

2. Create a script that uses command success:
   ```bash
   vim ~/bin/check_file
   ```

3. Enter:
   ```bash
   #!/bin/bash
   # Use command exit status in if
   
   FILE="/etc/passwd"
   
   if cat "$FILE" > /dev/null 2>&1; then
       echo "Successfully read $FILE"
   else
       echo "Could not read $FILE"
   fi
   ```

4. Test with different files:
   ```bash
   chmod 755 ~/bin/check_file
   check_file
   ```

5. Create a script demonstrating true and false:
   ```bash
   vim ~/bin/true_false_demo
   ```

6. Enter:
   ```bash
   #!/bin/bash
   
   echo "Testing true:"
   if true; then
       echo "  true returned success"
   fi
   
   echo "Testing false:"
   if false; then
       echo "  false returned success"
   else
       echo "  false returned failure"
   fi
   
   echo "Testing command list (last wins):"
   if false; true; then
       echo "  'false; true' = success"
   fi
   
   if true; false; then
       echo "  'true; false' = success"
   else
       echo "  'true; false' = failure"
   fi
   ```

7. Run and observe:
   ```bash
   chmod 755 ~/bin/true_false_demo
   true_false_demo
   ```

**Questions to answer:**
- What exit status means success?
- What does `$?` contain?
- When multiple commands follow if, which one determines the result?

---

### Exercise 3: File Tests 

**Objective:** Master file testing expressions.

**Tasks:**

1. Create a comprehensive file checker:
   ```bash
   vim ~/bin/file_checker
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Comprehensive file checking script
   
   if [ -z "$1" ]; then
       echo "Usage: file_checker <filename>"
       exit 1
   fi
   
   FILE="$1"
   
   echo "Checking: $FILE"
   echo "===================="
   
   if [ -e "$FILE" ]; then
       echo "✓ File exists"
       
       # Type checks
       if [ -f "$FILE" ]; then
           echo "  Type: Regular file"
       elif [ -d "$FILE" ]; then
           echo "  Type: Directory"
       elif [ -L "$FILE" ]; then
           echo "  Type: Symbolic link"
       elif [ -b "$FILE" ]; then
           echo "  Type: Block device"
       elif [ -c "$FILE" ]; then
           echo "  Type: Character device"
       fi
       
       # Permission checks
       echo "  Permissions:"
       [ -r "$FILE" ] && echo "    - Readable"
       [ -w "$FILE" ] && echo "    - Writable"
       [ -x "$FILE" ] && echo "    - Executable"
       
       # Size check
       if [ -s "$FILE" ]; then
           echo "  Size: Non-empty"
       else
           echo "  Size: Empty (zero bytes)"
       fi
   else
       echo "✗ File does not exist"
       exit 1
   fi
   ```

3. Test with various files:
   ```bash
   chmod 755 ~/bin/file_checker
   file_checker /etc/passwd
   file_checker /home
   file_checker /dev/null
   file_checker ~/.bashrc
   file_checker /nonexistent
   ```

4. Test file comparison:
   ```bash
   vim ~/bin/compare_files
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Compare two files
   
   FILE1="$1"
   FILE2="$2"
   
   if [ -z "$FILE1" ] || [ -z "$FILE2" ]; then
       echo "Usage: compare_files <file1> <file2>"
       exit 1
   fi
   
   if [ "$FILE1" -nt "$FILE2" ]; then
       echo "$FILE1 is newer than $FILE2"
   elif [ "$FILE1" -ot "$FILE2" ]; then
       echo "$FILE1 is older than $FILE2"
   else
       echo "Files have same modification time"
   fi
   
   if [ "$FILE1" -ef "$FILE2" ]; then
       echo "Files are the same (hard link)"
   fi
   ```

6. Test:
   ```bash
   chmod 755 ~/bin/compare_files
   touch file1
   sleep 1
   touch file2
   compare_files file1 file2
   ```

**Questions to answer:**
- What does `-e` test?
- What's the difference between `-f` and `-e`?
- What does `-s` test?
- When would you use `-nt` or `-ot`?

---

### Exercise 4: String Tests 

**Objective:** Practice string comparisons.

**Tasks:**

1. Create a string testing script:
   ```bash
   vim ~/bin/string_test
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # String testing demonstration
   
   read -p "Enter a string: " input
   
   # Check if empty
   if [ -z "$input" ]; then
       echo "You entered an empty string"
       exit 0
   fi
   
   echo "String length is non-zero"
   echo "You entered: '$input'"
   
   # Compare with specific values
   if [ "$input" == "yes" ]; then
       echo "You said yes!"
   elif [ "$input" == "no" ]; then
       echo "You said no!"
   else
       echo "You said something else"
   fi
   ```

3. Test:
   ```bash
   chmod 755 ~/bin/string_test
   string_test
   ```

4. Create a case-insensitive comparison:
   ```bash
   vim ~/bin/string_compare
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # String comparison examples
   
   STR1="apple"
   STR2="banana"
   STR3="apple"
   
   echo "Comparing '$STR1' and '$STR2':"
   if [ "$STR1" == "$STR2" ]; then
       echo "  Strings are equal"
   else
       echo "  Strings are not equal"
   fi
   
   echo "Comparing '$STR1' and '$STR3':"
   if [ "$STR1" == "$STR3" ]; then
       echo "  Strings are equal"
   else
       echo "  Strings are not equal"
   fi
   
   # Sorting order (must escape < and >)
   echo "Checking sort order:"
   if [ "$STR1" \< "$STR2" ]; then
       echo "  '$STR1' sorts before '$STR2'"
   fi
   ```

6. Run:
   ```bash
   chmod 755 ~/bin/string_compare
   string_compare
   ```

**Questions to answer:**
- What's the difference between `-z` and `-n`?
- Why must we quote string variables in tests?
- Why do we escape `<` and `>` in `[ ]`?

---

### Exercise 5: Integer Tests 

**Objective:** Practice integer comparisons.

**Tasks:**

1. Create an integer testing script:
   ```bash
   vim ~/bin/int_test
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Integer testing script
   
   read -p "Enter a number: " num
   
   # Check if it's a valid integer
   if ! [[ "$num" =~ ^-?[0-9]+$ ]]; then
       echo "Error: Not a valid integer" >&2
       exit 1
   fi
   
   echo "Analyzing: $num"
   
   # Sign check
   if [ "$num" -eq 0 ]; then
       echo "  Number is zero"
   elif [ "$num" -lt 0 ]; then
       echo "  Number is negative"
   else
       echo "  Number is positive"
   fi
   
   # Even/odd check
   if [ $((num % 2)) -eq 0 ]; then
       echo "  Number is even"
   else
       echo "  Number is odd"
   fi
   
   # Range check
   if [ "$num" -ge 1 ] && [ "$num" -le 100 ]; then
       echo "  Number is between 1 and 100"
   fi
   ```

3. Test with various inputs:
   ```bash
   chmod 755 ~/bin/int_test
   int_test  # Try: 42, -5, 0, abc, 150
   ```

4. Create a grade calculator:
   ```bash
   vim ~/bin/grade_calc
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Grade calculator
   
   read -p "Enter score (0-100): " score
   
   if ! [[ "$score" =~ ^[0-9]+$ ]]; then
       echo "Invalid score" >&2
       exit 1
   fi
   
   if [ "$score" -gt 100 ] || [ "$score" -lt 0 ]; then
       echo "Score must be between 0 and 100" >&2
       exit 1
   fi
   
   if [ "$score" -ge 90 ]; then
       grade="A"
   elif [ "$score" -ge 80 ]; then
       grade="B"
   elif [ "$score" -ge 70 ]; then
       grade="C"
   elif [ "$score" -ge 60 ]; then
       grade="D"
   else
       grade="F"
   fi
   
   echo "Score: $score, Grade: $grade"
   ```

6. Test:
   ```bash
   chmod 755 ~/bin/grade_calc
   grade_calc  # Try: 95, 82, 73, 65, 45
   ```

**Questions to answer:**
- What operators are used for integer comparisons?
- Why use `-eq` instead of `==` for integers in `[ ]`?
- What does `$((num % 2))` calculate?

---

### Exercise 6: Modern Test Commands 

**Objective:** Use `[[ ]]` and `(( ))` effectively.

**Tasks:**

1. Compare `[ ]` vs `[[ ]]`:
   ```bash
   vim ~/bin/bracket_compare
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Comparing [ ] and [[ ]]
   
   FILE="test file.txt"
   touch "$FILE"
   
   echo "Testing with [ ]:"
   # This requires quoting
   if [ -f "$FILE" ]; then
       echo "  File exists ([ ])"
   fi
   
   echo "Testing with [[ ]]:"
   # [[ ]] handles this more gracefully
   if [[ -f $FILE ]]; then
       echo "  File exists ([[ ]])"
   fi
   
   rm "$FILE"
   
   # Pattern matching (only in [[ ]])
   FILENAME="report.txt"
   echo ""
   echo "Pattern matching with [[ ]]:"
   if [[ $FILENAME == *.txt ]]; then
       echo "  $FILENAME is a text file"
   fi
   
   if [[ $FILENAME == report.* ]]; then
       echo "  $FILENAME is a report file"
   fi
   ```

3. Test:
   ```bash
   chmod 755 ~/bin/bracket_compare
   bracket_compare
   ```

4. Practice regex matching:
   ```bash
   vim ~/bin/regex_test
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Regular expression matching with [[ =~ ]]
   
   read -p "Enter an email address: " email
   
   # Email regex (simplified)
   if [[ "$email" =~ ^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$ ]]; then
       echo "Valid email format"
   else
       echo "Invalid email format"
   fi
   
   read -p "Enter a phone number (XXX-XXX-XXXX): " phone
   
   if [[ "$phone" =~ ^[0-9]{3}-[0-9]{3}-[0-9]{4}$ ]]; then
       echo "Valid phone format"
   else
       echo "Invalid phone format"
   fi
   ```

6. Test:
   ```bash
   chmod 755 ~/bin/regex_test
   regex_test
   ```

7. Practice with `(( ))`:
   ```bash
   vim ~/bin/arithmetic_test
   ```

8. Enter:
   ```bash
   #!/bin/bash
   # Arithmetic tests with (( ))
   
   read -p "Enter a number: " num
   
   # Using (( )) - note the natural operators
   if ((num == 0)); then
       echo "Number is zero"
   elif ((num < 0)); then
       echo "Number is negative"
   else
       echo "Number is positive"
   fi
   
   # Complex arithmetic conditions
   if ((num >= 1 && num <= 10)); then
       echo "Number is between 1 and 10"
   fi
   
   if ((num % 2 == 0)); then
       echo "Number is even"
   fi
   
   # Arithmetic in condition
   if ((num * 2 > 100)); then
       echo "Doubled value exceeds 100"
   fi
   ```

9. Test:
   ```bash
   chmod 755 ~/bin/arithmetic_test
   arithmetic_test
   ```

**Questions to answer:**
- What can `[[ ]]` do that `[ ]` cannot?
- What is the `=~` operator used for?
- Why is `(( ))` more natural for integer comparisons?

---

### Exercise 7: Combining Expressions 

**Objective:** Use logical operators to combine tests.

**Tasks:**

1. Create a complex condition script:
   ```bash
   vim ~/bin/complex_test
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Combining expressions with logical operators
   
   read -p "Enter your age: " age
   read -p "Do you have a license? (yes/no): " license
   
   # Validate input
   if ! [[ "$age" =~ ^[0-9]+$ ]]; then
       echo "Invalid age" >&2
       exit 1
   fi
   
   # Complex condition: age >= 16 AND has license
   if [[ "$age" -ge 16 && "$license" == "yes" ]]; then
       echo "You can drive!"
   elif [[ "$age" -ge 16 && "$license" != "yes" ]]; then
       echo "You're old enough but need a license"
   elif [[ "$age" -lt 16 ]]; then
       echo "You're too young to drive"
   fi
   
   # Using OR
   echo ""
   if [[ "$age" -lt 13 || "$age" -gt 65 ]]; then
       echo "You may qualify for a discount"
   fi
   
   # Using NOT
   if [[ ! "$license" == "yes" ]]; then
       echo "You don't have a license"
   fi
   ```

3. Test with various inputs:
   ```bash
   chmod 755 ~/bin/complex_test
   complex_test
   ```

4. Create a range checker:
   ```bash
   vim ~/bin/range_check
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Range checking with combined conditions
   
   MIN=1
   MAX=100
   
   read -p "Enter a number: " num
   
   # Method 1: Using &&
   echo "Method 1 (&&):"
   if [[ "$num" -ge "$MIN" && "$num" -le "$MAX" ]]; then
       echo "  $num is within range [$MIN-$MAX]"
   else
       echo "  $num is outside range [$MIN-$MAX]"
   fi
   
   # Method 2: Using negation
   echo "Method 2 (! with ||):"
   if [[ ! ("$num" -lt "$MIN" || "$num" -gt "$MAX") ]]; then
       echo "  $num is within range"
   else
       echo "  $num is outside range"
   fi
   
   # Method 3: Using (( ))
   echo "Method 3 ((( ))):"
   if ((num >= MIN && num <= MAX)); then
       echo "  $num is within range"
   else
       echo "  $num is outside range"
   fi
   ```

6. Test:
   ```bash
   chmod 755 ~/bin/range_check
   range_check  # Try: 50, 0, 100, 101, -5
   ```

**Questions to answer:**
- What's the difference between `-a` and `&&`?
- How do you negate an entire compound expression?
- Why do parentheses need escaping in `[ ]` but not in `[[ ]]`?

---

### Exercise 8: Control Operators 

**Objective:** Use && and || for simple branching.

**Tasks:**

1. Practice control operators:
   ```bash
   vim ~/bin/control_ops
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Control operators for simple branching
   
   # && - second command runs only if first succeeds
   echo "Testing &&:"
   [ -d /tmp ] && echo "  /tmp exists"
   [ -d /nonexistent ] && echo "  This won't print"
   
   # || - second command runs only if first fails
   echo ""
   echo "Testing ||:"
   [ -d /nonexistent ] || echo "  /nonexistent doesn't exist"
   [ -d /tmp ] || echo "  This won't print"
   
   # Combining for create-if-missing pattern
   echo ""
   DIR="test_dir"
   echo "Creating $DIR if it doesn't exist:"
   [ -d "$DIR" ] || mkdir "$DIR" && echo "  Directory ready"
   ls -d "$DIR"
   rmdir "$DIR"
   
   # Error handling pattern
   echo ""
   echo "Error handling pattern:"
   [ -f /etc/passwd ] && echo "  Found passwd file" || echo "  passwd file missing!"
   ```

3. Test:
   ```bash
   chmod 755 ~/bin/control_ops
   control_ops
   ```

**Questions to answer:**
- When does the command after `&&` execute?
- When does the command after `||` execute?
- How is this different from using if/else?

---

## CHALLENGE SECTION

### Challenge 1: Concepts and Theory (10 questions)

Answer the following questions:

1. **What is flow control, and why is it important in scripts?**

2. **What does the `if` statement evaluate to determine which branch to execute?**

3. **What is an exit status, and what values indicate success and failure?**

4. **What special parameter holds the exit status of the last command?**

5. **What do the `true` and `false` commands do?**

6. **What are the two equivalent forms of the `test` command?**

7. **Why must you include spaces around `[` and `]`?**

8. **What file expression tests if a file exists?**

9. **What is the difference between `-f` and `-d` file tests?**

10. **What does `-z` test for strings?**

11. **Why must string comparison operators `<` and `>` be escaped in `[ ]`?**

12. **What operator is used for integer equality in `[ ]`?**

13. **What is the difference between `[ ]` and `[[ ]]`?**

14. **What does the `=~` operator do in `[[ ]]`?**

15. **What is `(( ))` used for?**

16. **What are the logical operators in `[[ ]]`?**

17. **What does the `&&` control operator do?**

18. **What does the `||` control operator do?**

19. **Why should you always quote variables in test expressions?**

20. **What does `exit 1` do in a script?**

---

### Challenge 2: Predict the Output (15 questions)

What does each code snippet output?

**1.**
```bash
x=10
if [ "$x" -gt 5 ]; then echo "big"; else echo "small"; fi
```

**2.**
```bash
if true; then echo "yes"; fi
```

**3.**
```bash
if false; then echo "yes"; else echo "no"; fi
```

**4.**
```bash
if true; false; then echo "yes"; else echo "no"; fi
```

**5.**
```bash
str=""
if [ -z "$str" ]; then echo "empty"; else echo "not empty"; fi
```

**6.**
```bash
str="hello"
if [ -n "$str" ]; then echo "has content"; fi
```

**7.**
```bash
num=7
if [ $((num % 2)) -eq 0 ]; then echo "even"; else echo "odd"; fi
```

**8.**
```bash
if [[ "hello.txt" == *.txt ]]; then echo "text file"; fi
```

**9.**
```bash
if ((5 > 3)); then echo "yes"; fi
```

**10.**
```bash
x=0
if ((x)); then echo "true"; else echo "false"; fi
```

**11.**
```bash
[ -d /tmp ] && echo "exists"
```

**12.**
```bash
[ -d /nonexistent ] || echo "missing"
```

**13.**
```bash
a=5; b=10
if [ "$a" -lt "$b" -a "$b" -lt 20 ]; then echo "in range"; fi
```

**14.**
```bash
if [[ "abc123" =~ ^[a-z]+[0-9]+$ ]]; then echo "match"; fi
```

**15.**
```bash
x=5
if [ "$x" -eq 5 ]; then
    if [ "$x" -lt 10 ]; then
        echo "small five"
    fi
fi
```

---

### Challenge 3: Write Scripts (4 tasks)

Write complete scripts for these specifications:

**Task 1: File Type Checker**
Write a script that:
- Takes a filename as argument
- Reports whether it's a file, directory, link, or doesn't exist
- Shows permissions (readable, writable, executable)

**Task 2: String Validator**
Write a script that:
- Prompts for a username
- Checks it's not empty
- Checks length is between 3-20 characters
- Checks it contains only alphanumeric characters (use regex)

**Task 3: File Comparison**
Write a script that:
- Takes two filenames as arguments
- Checks both files exist
- Reports which is newer
- Reports if they're the same file (hard link)

**Task 4: Menu System**
Write a script that:
- Displays a menu of options (1-4)
- Prompts for choice
- Validates choice is 1-4
- Executes different code for each option
- Has option 4 to quit

---

### Challenge 4: Input Validation Helper Functions

**Input Validation Suite**

Create a library of validation functions:
- `is_integer` - Returns 0 if argument is integer
- `is_positive` - Returns 0 if argument is positive integer
- `is_in_range` - Takes value, min, max; returns 0 if in range
- `is_email` - Returns 0 if argument looks like email
- `is_file_readable` - Returns 0 if file exists and is readable

---

### Challenge 5: True/False Questions (15 questions)

Mark each statement True or False and explain:

1. The `if` statement tests the exit status of commands.

2. An exit status of 1 means success.

3. `[ ]` and `test` are identical.

4. You must have an `else` clause in every `if` statement.

5. `[[ ]]` is POSIX-compliant.

6. The `-e` file test checks if a file is executable.

7. `-z "$var"` is true when the variable is empty.

8. Integer comparisons in `[ ]` use `-eq`, `-lt`, `-gt`, etc.

9. `(( ))` requires variables to have `$` prefix.

10. `&&` executes the second command only if the first fails.

11. `||` can be used for error handling.

12. Pattern matching with `==` works in both `[ ]` and `[[ ]]`.

13. Regular expressions work with the `=~` operator in `[[ ]]`.

14. `elif` is short for "else if".

15. The `!` operator negates the result of an expression.

---

### Challenge 6: Code Analysis

Analyze this script and answer the questions:

```bash
#!/bin/bash

validate_input() {
    local input="$1"
    
    if [[ -z "$input" ]]; then
        return 1
    fi
    
    if [[ ! "$input" =~ ^[0-9]+$ ]]; then
        return 2
    fi
    
    if (( input < 1 || input > 100 )); then
        return 3
    fi
    
    return 0
}

read -p "Enter a number (1-100): " num

validate_input "$num"
result=$?

if [ $result -eq 0 ]; then
    echo "Valid input: $num"
elif [ $result -eq 1 ]; then
    echo "Error: Empty input" >&2
elif [ $result -eq 2 ]; then
    echo "Error: Not a number" >&2
elif [ $result -eq 3 ]; then
    echo "Error: Out of range" >&2
fi

exit $result
```

**Questions:**

1. What does the `validate_input` function do?
2. What do the different return values mean?
3. Why is `$?` captured into `result` immediately?
4. What does `>&2` do?
5. What exit status will the script have if input is valid?
6. How would you modify this to accept negative numbers?

---

### Challenge 7: Practical Application

**Scenario:** Create a backup script that:

1. Checks if source directory exists
2. Checks if destination is writable
3. Checks if there's enough disk space (simplified: destination has > 1GB free)
4. Creates backup only if all checks pass
5. Uses appropriate exit codes
6. Provides meaningful error messages

**Requirements:**
- Use functions for each check
- Use proper quoting
- Handle errors gracefully
- Use both `[[ ]]` and `(( ))` where appropriate

---
## Additional Resources

**Bash Documentation:**
- `man bash` (sections: CONDITIONAL EXPRESSIONS, Compound Commands)
- `man test`
- `help test`
- `help [[`
- `help if`

**Online Resources:**
- Bash Guide: https://mywiki.wooledge.org/BashGuide/TestsAndConditionals
- ShellCheck: https://www.shellcheck.net/

**Quick Reference:**

| Task | test / [ ] | [[ ]] | (( )) |
|------|-----------|-------|-------|
| String equal | `=` or `==` | `==` | N/A |
| String not equal | `!=` | `!=` | N/A |
| Integer equal | `-eq` | `-eq` | `==` |
| Integer less than | `-lt` | `-lt` | `<` |
| Integer greater than | `-gt` | `-gt` | `>` |
| AND | `-a` | `&&` | `&&` |
| OR | `-o` | `\|\|` | `\|\|` |
| NOT | `!` | `!` | `!` |
| Pattern match | N/A | `==` | N/A |
| Regex match | N/A | `=~` | N/A |

---

**End of Lab Guide**
