# Chapter 26: Top-Down Design
## Lab Guide with Outline, Exercises, and Challenges

---

### Introduction to Top-Down Design

As programs become larger and more complex, they become more difficult to design, code, and maintain. **Top-down design** is a technique that breaks large, complex tasks into smaller, simpler tasks. This approach is well-suited to shell programming and helps create maintainable, reusable code.

**Key Concept:** Start with the big picture, then progressively refine each component into smaller, more detailed pieces.

---

### 1. Understanding Top-Down Design

#### 1.1 The Concept

Top-down design works by identifying top-level steps and developing increasingly detailed views of those steps.

**Real-World Example: Going to the Market**

**High-level steps:**
1. Get in car
2. Drive to market
3. Park car
4. Enter market
5. Purchase food
6. Return to car
7. Drive home
8. Park car
9. Enter house

**Breaking down "Park car":**
1. Find parking space
2. Drive car into space
3. Turn off motor
4. Set parking brake
5. Exit car
6. Lock car

**Breaking down "Turn off motor":**
1. Turn off ignition
2. Remove ignition key

Each subtask can be broken down until fully defined.

#### 1.2 Benefits of Top-Down Design

- Makes complex problems manageable
- Allows testing individual components
- Promotes code reuse
- Simplifies debugging
- Improves readability
- Facilitates teamwork (different people can work on different functions)

---

### 2. Shell Functions

Shell functions are "mini-scripts" that reside inside other scripts and act as autonomous programs. They are the primary mechanism for implementing top-down design in shell scripting.

#### 2.1 Function Syntax

**Formal syntax:**
```bash
function name {
    commands
    return
}
```

**Simpler (preferred) syntax:**
```bash
name () {
    commands
    return
}
```

**Components:**
- `name` - Function name (follows same rules as variables)
- `commands` - One or more commands to execute
- `return` - Optional; terminates function and returns to caller

#### 2.2 Basic Function Example

```bash
#!/bin/bash
# Shell function demo

function step2 {
    echo "Step 2"
    return
}

# Main program starts here
echo "Step 1"
step2
echo "Step 3"
```

**Output:**
```
Step 1
Step 2
Step 3
```

**Execution flow:**
1. Shell reads function definition (lines 4-7)
2. Execution begins at line 10 (`echo "Step 1"`)
3. Line 11 calls `step2` function
4. Control jumps to function body (line 5)
5. `return` returns control to line 12
6. Line 12 executes (`echo "Step 3"`)

#### 2.3 Function Naming Rules

Function names must:
- Start with a letter or underscore
- Contain only letters, numbers, underscores
- Not contain spaces or punctuation
- Not conflict with built-in commands (use unique names)

**Good function names:**
```bash
report_uptime
get_disk_space
validate_input
process_file
```

**Bad function names:**
```bash
1st_function    # Starts with number
my-function     # Contains hyphen
my function     # Contains space
```

#### 2.4 Function Definition Location

**Critical:** Functions must be defined before they are called!

**Correct:**
```bash
#!/bin/bash

my_function () {
    echo "Function executed"
}

# Main program
my_function    # Works - function defined above
```

**Incorrect:**
```bash
#!/bin/bash

# Main program
my_function    # ERROR - function not yet defined

my_function () {
    echo "Function executed"
}
```

---

### 3. Building a Report Generator with Functions

#### 3.1 Initial Script Structure

Our report generator will produce an HTML system information page:

```bash
#!/bin/bash
# Program to output a system information page

TITLE="System Information Report For $HOSTNAME"
CURRENT_TIME="$(date +"%x %r %Z")"
TIMESTAMP="Generated $CURRENT_TIME, by $USER"

cat << _EOF_
<html>
<head>
    <title>$TITLE</title>
</head>
<body>
    <h1>$TITLE</h1>
    <p>$TIMESTAMP</p>
</body>
</html>
_EOF_
```

#### 3.2 Identifying Subtasks

We want to add:
1. **System uptime and load** - Time since last reboot
2. **Disk space utilization** - Storage device usage
3. **Home space utilization** - Storage used by each user

#### 3.3 Adding Function Placeholders (Stubs)

```bash
#!/bin/bash
# Program to output a system information page

TITLE="System Information Report For $HOSTNAME"
CURRENT_TIME="$(date +"%x %r %Z")"
TIMESTAMP="Generated $CURRENT_TIME, by $USER"

report_uptime () {
    return
}

report_disk_space () {
    return
}

report_home_space () {
    return
}

cat << _EOF_
<html>
<head>
    <title>$TITLE</title>
</head>
<body>
    <h1>$TITLE</h1>
    <p>$TIMESTAMP</p>
    $(report_uptime)
    $(report_disk_space)
    $(report_home_space)
</body>
</html>
_EOF_
```

#### 3.4 Implementing Functions

**report_uptime function:**
```bash
report_uptime () {
    cat << _EOF_
    <h2>System Uptime</h2>
    <pre>$(uptime)</pre>
_EOF_
    return
}
```

**report_disk_space function:**
```bash
report_disk_space () {
    cat << _EOF_
    <h2>Disk Space Utilization</h2>
    <pre>$(df -h)</pre>
_EOF_
    return
}
```

**report_home_space function:**
```bash
report_home_space () {
    cat << _EOF_
    <h2>Home Space Utilization</h2>
    <pre>$(du -sh /home/*)</pre>
_EOF_
    return
}
```

---

### 4. Local Variables

#### 4.1 Global vs Local Variables

**Global variables:**
- Accessible throughout the entire script
- Persist for the lifetime of the script
- Can cause naming conflicts

**Local variables:**
- Only accessible within the function where defined
- Cease to exist when function terminates
- Prevent naming conflicts
- Make functions portable and reusable

#### 4.2 Creating Local Variables

Use the `local` keyword:

```bash
#!/bin/bash
# local-vars: script to demonstrate local variables

foo=0    # global variable foo

funct_1 () {
    local foo    # variable local to funct_1
    foo=1
    echo "funct_1: foo = $foo"
}

funct_2 () {
    local foo    # variable local to funct_2
    foo=2
    echo "funct_2: foo = $foo"
}

echo "global: foo = $foo"
funct_1
echo "global: foo = $foo"
funct_2
echo "global: foo = $foo"
```

**Output:**
```
global: foo = 0
funct_1: foo = 1
global: foo = 0
funct_2: foo = 2
global: foo = 0
```

**Key observation:** Local variables in functions don't affect global variables with the same name.

#### 4.3 Why Use Local Variables?

1. **Independence** - Functions don't interfere with each other
2. **Portability** - Functions can be copied between scripts
3. **Safety** - Prevents accidental variable overwriting
4. **Clarity** - Makes variable scope explicit

#### 4.4 Best Practice: Always Use Local Variables

```bash
calculate_total () {
    local price="$1"
    local quantity="$2"
    local total
    
    total=$((price * quantity))
    echo "$total"
}

result=$(calculate_total 10 5)
echo "Total: $result"
```

---

### 5. Shell Functions and Redirection

#### 5.1 Functions as Group Commands

The commands inside a function's curly braces form a **group command**, which can be redirected as a single unit.

**Group command syntax:**
```bash
{ command1; command2; command3; } > output.txt
```

**Function equivalent:**
```bash
my_function () {
    command1
    command2
    command3
}

my_function > output.txt
```

#### 5.2 Redirecting Function Output

**To a file:**
```bash
my_funct () {
    echo "My Documents"
    ls ~/Documents
    echo "My Music"
    ls ~/Music
}

my_funct > my_directories.txt
```

**To a pipeline:**
```bash
my_funct | sort
```

**To a variable (command substitution):**
```bash
my_var="$(my_funct)"
```

#### 5.3 Redirecting Function Input

Functions can also receive redirected input:

```bash
my_funct () {
    cat    # Reads from stdin
}

my_funct < input.txt
```

#### 5.4 Practical Example

```bash
#!/bin/bash

generate_report () {
    echo "=== System Report ==="
    echo "Date: $(date)"
    echo "User: $USER"
    echo "Hostname: $HOSTNAME"
    echo ""
    echo "=== Disk Usage ==="
    df -h
    echo ""
    echo "=== Memory ==="
    free -h
}

# Output to screen
generate_report

# Output to file
generate_report > system_report.txt

# Output through pipeline
generate_report | grep -i "disk"
```

---

### 6. Keep Scripts Running (Stubs)

#### 6.1 What Are Stubs?

**Stubs** are placeholder functions that allow a program to remain runnable during development. They contain minimal code—often just feedback messages or a `return` statement.

#### 6.2 Why Use Stubs?

1. **Verify logical flow** - Ensure functions are called correctly
2. **Detect errors early** - Problems are easier to isolate
3. **Incremental development** - Build and test one piece at a time
4. **Team development** - Different people can work on different functions

#### 6.3 Creating Effective Stubs

**Minimal stub:**
```bash
report_uptime () {
    return
}
```

**Better stub (with feedback):**
```bash
report_uptime () {
    echo "Function report_uptime executed."
    return
}
```

**Example output with feedback stubs:**
```html
<html>
<head>
<title>System Information Report For linuxbox</title>
</head>
<body>
<h1>System Information Report For linuxbox</h1>
<p>Generated 03/20/2009 05:17:26 AM EDT, by me</p>
Function report_uptime executed.
Function report_disk_space executed.
Function report_home_space executed.
</body>
</html>
```

The feedback confirms all three functions are being called.

#### 6.4 Stub Development Workflow

1. **Write main program structure**
2. **Add stub functions** with feedback
3. **Test** - Verify logical flow
4. **Implement one function** at a time
5. **Test after each implementation**
6. **Repeat** until all functions are complete

---

### 7. Shell Functions in .bashrc

#### 7.1 Functions vs Aliases

Shell functions are preferred over aliases because they:
- Support more complex logic
- Accept arguments
- Can use control structures
- Are more portable

#### 7.2 Adding Functions to .bashrc

```bash
# Add to ~/.bashrc

ds () {
    echo "Disk Space Utilization For $HOSTNAME"
    df -h
}

mybackup () {
    local source="$1"
    local dest="$2"
    tar -czvf "$dest" "$source"
}

mkcd () {
    mkdir -p "$1" && cd "$1"
}
```

**Reload .bashrc:**
```bash
source ~/.bashrc
# or
. ~/.bashrc
```

#### 7.3 Useful Personal Functions

**Quick directory creation and navigation:**
```bash
mkcd () {
    mkdir -p "$1" && cd "$1"
}
```

**Find files by pattern:**
```bash
ff () {
    find . -name "*$1*"
}
```

**Show path nicely:**
```bash
path () {
    echo $PATH | tr ':' '\n'
}
```

---

### 8. Complete Script Example

Here's the complete report generator with all concepts applied:

```bash
#!/bin/bash
# sys_info_page: A system information report generator
# Author: Student Name
# Date: 2024-01-15

# Constants
TITLE="System Information Report For $HOSTNAME"
CURRENT_TIME="$(date +"%x %r %Z")"
TIMESTAMP="Generated $CURRENT_TIME, by $USER"

# Functions

report_uptime () {
    cat << _EOF_
    <h2>System Uptime</h2>
    <pre>$(uptime)</pre>
_EOF_
    return
}

report_disk_space () {
    cat << _EOF_
    <h2>Disk Space Utilization</h2>
    <pre>$(df -h)</pre>
_EOF_
    return
}

report_home_space () {
    cat << _EOF_
    <h2>Home Space Utilization</h2>
    <pre>$(du -sh /home/* 2>/dev/null)</pre>
_EOF_
    return
}

# Main Program

cat << _EOF_
<html>
<head>
    <title>$TITLE</title>
    <style>
        body { font-family: sans-serif; margin: 20px; }
        h1 { color: #333; }
        h2 { color: #666; }
        pre { background: #f4f4f4; padding: 10px; }
    </style>
</head>
<body>
    <h1>$TITLE</h1>
    <p>$TIMESTAMP</p>
    $(report_uptime)
    $(report_disk_space)
    $(report_home_space)
</body>
</html>
_EOF_
```

**Usage:**
```bash
chmod 755 sys_info_page
./sys_info_page > report.html
firefox report.html
```

---

## EXERCISES (90-minute lab)

### Setup

1. Create working directory:
   ```bash
   mkdir -p ~/function_lab
   cd ~/function_lab
   ```

2. Ensure ~/bin exists and is in PATH:
   ```bash
   mkdir -p ~/bin
   echo $PATH | grep ~/bin || echo 'export PATH=~/bin:"$PATH"' >> ~/.bashrc
   source ~/.bashrc
   ```

---

### Exercise 1: Basic Function Creation 

**Objective:** Create and understand basic shell functions.

**Tasks:**

1. Create a script with a simple function:
   ```bash
   vim ~/bin/func_demo
   ```

2. Enter this content:
   ```bash
   #!/bin/bash
   # Function demonstration
   
   say_hello () {
       echo "Hello from the function!"
   }
   
   # Main program
   echo "Before function call"
   say_hello
   echo "After function call"
   ```

3. Make executable and run:
   ```bash
   chmod 755 ~/bin/func_demo
   func_demo
   ```

4. Add another function using formal syntax:
   ```bash
   vim ~/bin/func_demo
   ```

5. Modify to include:
   ```bash
   #!/bin/bash
   # Function demonstration
   
   say_hello () {
       echo "Hello from say_hello!"
   }
   
   function say_goodbye {
       echo "Goodbye from say_goodbye!"
   }
   
   # Main program
   echo "Starting program"
   say_hello
   say_goodbye
   echo "Program complete"
   ```

6. Run and observe:
   ```bash
   func_demo
   ```

**Questions to answer:**
- What is the difference between the two function syntaxes?
- In what order are functions defined vs executed?
- What happens if you call a function before it's defined?

---

### Exercise 2: Functions with Multiple Commands 

**Objective:** Create functions that perform multiple operations.

**Tasks:**

1. Create a system information script:
   ```bash
   vim ~/bin/sysinfo_funcs
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # System info with functions
   
   show_date () {
       echo "===== Date and Time ====="
       date
       echo ""
   }
   
   show_user () {
       echo "===== User Information ====="
       echo "Username: $USER"
       echo "Home: $HOME"
       echo "Shell: $SHELL"
       echo ""
   }
   
   show_system () {
       echo "===== System Information ====="
       echo "Hostname: $HOSTNAME"
       uname -a
       echo ""
   }
   
   # Main program
   echo "System Information Report"
   echo "========================="
   echo ""
   show_date
   show_user
   show_system
   echo "Report complete."
   ```

3. Run and observe:
   ```bash
   chmod 755 ~/bin/sysinfo_funcs
   sysinfo_funcs
   ```

4. Add a fourth function for disk space:
   ```bash
   show_disk () {
       echo "===== Disk Space ====="
       df -h | head -5
       echo ""
   }
   ```

5. Call it from main program and test.

**Questions to answer:**
- How many commands can a function contain?
- What determines where function output appears?
- How would you save this output to a file?

---

### Exercise 3: Local vs Global Variables 

**Objective:** Understand variable scope in functions.

**Tasks:**

1. Create a variable scope demonstration:
   ```bash
   vim ~/bin/scope_demo
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Variable scope demonstration
   
   # Global variable
   counter=0
   
   increment_global () {
       counter=$((counter + 1))
       echo "Inside function: counter = $counter"
   }
   
   increment_local () {
       local counter=100
       counter=$((counter + 1))
       echo "Inside function (local): counter = $counter"
   }
   
   # Main program
   echo "Initial: counter = $counter"
   
   increment_global
   echo "After increment_global: counter = $counter"
   
   increment_global
   echo "After increment_global: counter = $counter"
   
   increment_local
   echo "After increment_local: counter = $counter"
   
   increment_local
   echo "After increment_local: counter = $counter"
   ```

3. Run and observe:
   ```bash
   chmod 755 ~/bin/scope_demo
   scope_demo
   ```

4. Create a function conflict demonstration:
   ```bash
   vim ~/bin/conflict_demo
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Variable conflict demonstration
   
   name="Global Name"
   
   func_without_local () {
       name="Changed by function"
       echo "In func: $name"
   }
   
   func_with_local () {
       local name="Local Name"
       echo "In func: $name"
   }
   
   echo "Before: $name"
   func_without_local
   echo "After without local: $name"
   
   func_with_local
   echo "After with local: $name"
   ```

6. Run and compare results:
   ```bash
   chmod 755 ~/bin/conflict_demo
   conflict_demo
   ```

**Questions to answer:**
- What happened to the global counter after `increment_global`?
- What happened to the global counter after `increment_local`?
- Why is using `local` important for reusable functions?
- When might you intentionally NOT use local?

---

### Exercise 4: Function Stubs and Development 

**Objective:** Practice incremental development using stubs.

**Tasks:**

1. Create an HTML report generator with stubs:
   ```bash
   vim ~/bin/report_gen
   ```

2. Start with stubs:
   ```bash
   #!/bin/bash
   # Report generator with stubs
   
   report_header () {
       echo "Function report_header executed"
       return
   }
   
   report_body () {
       echo "Function report_body executed"
       return
   }
   
   report_footer () {
       echo "Function report_footer executed"
       return
   }
   
   # Main program
   echo "<html>"
   report_header
   report_body
   report_footer
   echo "</html>"
   ```

3. Test the stub version:
   ```bash
   chmod 755 ~/bin/report_gen
   report_gen
   ```

4. Implement `report_header`:
   ```bash
   report_header () {
       cat << _EOF_
   <head>
       <title>My Report</title>
   </head>
   _EOF_
   }
   ```

5. Test again (other functions still stubs):
   ```bash
   report_gen
   ```

6. Implement `report_body`:
   ```bash
   report_body () {
       cat << _EOF_
   <body>
       <h1>System Report</h1>
       <p>Generated: $(date)</p>
       <p>User: $USER</p>
   </body>
   _EOF_
   }
   ```

7. Test again:
   ```bash
   report_gen
   ```

8. Implement `report_footer`:
   ```bash
   report_footer () {
       cat << _EOF_
   <footer>
       <p>End of report</p>
   </footer>
   _EOF_
   }
   ```

9. Final test:
   ```bash
   report_gen > test.html
   cat test.html
   ```

**Questions to answer:**
- Why is testing after each function implementation useful?
- What did the stub output tell you before implementation?
- How does this approach help with debugging?

---

### Exercise 5: Function Output Redirection 

**Objective:** Practice redirecting function output.

**Tasks:**

1. Create a script demonstrating redirection:
   ```bash
   vim ~/bin/redirect_demo
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Function redirection demonstration
   
   list_files () {
       echo "Files in current directory:"
       ls -la
       echo ""
       echo "Total: $(ls | wc -l) items"
   }
   
   # Main program
   echo "=== Output to screen ==="
   list_files
   
   echo ""
   echo "=== Output saved to file ==="
   list_files > file_list.txt
   echo "Saved to file_list.txt"
   
   echo ""
   echo "=== Output through pipeline ==="
   list_files | grep "^d"
   
   echo ""
   echo "=== Output to variable ==="
   output="$(list_files)"
   echo "Captured ${#output} characters"
   ```

3. Run and observe:
   ```bash
   chmod 755 ~/bin/redirect_demo
   redirect_demo
   cat file_list.txt
   ```

4. Create a function with input redirection:
   ```bash
   vim ~/bin/input_redirect
   ```

5. Enter:
   ```bash
   #!/bin/bash
   # Function input redirection
   
   process_file () {
       local line_count=0
       while read line; do
           line_count=$((line_count + 1))
           echo "$line_count: $line"
       done
   }
   
   # Create test file
   echo -e "Line one\nLine two\nLine three" > test_input.txt
   
   # Process with input redirection
   echo "Processing test_input.txt:"
   process_file < test_input.txt
   ```

6. Run:
   ```bash
   chmod 755 ~/bin/input_redirect
   input_redirect
   ```

**Questions to answer:**
- What happens to the function output when you redirect it?
- How is piping different from file redirection?
- What does storing output in a variable allow you to do?

---

### Exercise 6: Building a Complete Application 

**Objective:** Create a complete multi-function script using top-down design.

**Tasks:**

1. Plan the application - a "System Health Check":
   - Check disk usage
   - Check memory usage
   - Check running processes
   - Check network connectivity
   - Generate summary

2. Create the script structure:
   ```bash
   vim ~/bin/health_check
   ```

3. Start with stubs:
   ```bash
   #!/bin/bash
   # System Health Check
   # Uses top-down design with functions
   
   # Constants
   TITLE="System Health Check"
   DATE="$(date)"
   
   # Function definitions (stubs)
   check_disk () {
       echo "[STUB] check_disk"
   }
   
   check_memory () {
       echo "[STUB] check_memory"
   }
   
   check_processes () {
       echo "[STUB] check_processes"
   }
   
   check_network () {
       echo "[STUB] check_network"
   }
   
   generate_summary () {
       echo "[STUB] generate_summary"
   }
   
   # Main Program
   echo "================================"
   echo "$TITLE"
   echo "Date: $DATE"
   echo "================================"
   echo ""
   
   check_disk
   check_memory
   check_processes
   check_network
   generate_summary
   
   echo ""
   echo "Health check complete."
   ```

4. Test stubs:
   ```bash
   chmod 755 ~/bin/health_check
   health_check
   ```

5. Implement functions one at a time:

   **check_disk:**
   ```bash
   check_disk () {
       echo "--- Disk Usage ---"
       df -h | grep "^/dev" | head -3
       echo ""
   }
   ```

   **check_memory:**
   ```bash
   check_memory () {
       echo "--- Memory Usage ---"
       free -h | head -2
       echo ""
   }
   ```

   **check_processes:**
   ```bash
   check_processes () {
       echo "--- Top 5 CPU Processes ---"
       ps aux --sort=-%cpu | head -6
       echo ""
   }
   ```

   **check_network:**
   ```bash
   check_network () {
       echo "--- Network Status ---"
       echo "Testing connectivity to google.com..."
       if ping -c 1 google.com &> /dev/null; then
           echo "Network: OK"
       else
           echo "Network: FAILED"
       fi
       echo ""
   }
   ```

   **generate_summary:**
   ```bash
   generate_summary () {
       local disk_usage
       disk_usage=$(df -h / | tail -1 | awk '{print $5}')
       
       echo "--- Summary ---"
       echo "Root disk usage: $disk_usage"
       echo "Logged in users: $(who | wc -l)"
       echo "Running processes: $(ps aux | wc -l)"
   }
   ```

6. Test complete application:
   ```bash
   health_check
   ```

7. Save output to file:
   ```bash
   health_check > ~/health_$(date +%Y%m%d).txt
   ```

**Questions to answer:**
- How does breaking into functions make the code more maintainable?
- Which function was easiest to implement? Why?
- How would you add a new check to this script?

---

### Exercise 7: Functions in .bashrc 

**Objective:** Add useful functions to your shell environment.

**Tasks:**

1. Add functions to .bashrc:
   ```bash
   vim ~/.bashrc
   ```

2. Add at the end of file:
   ```bash
   # Custom functions
   
   # Create directory and change into it
   mkcd () {
       mkdir -p "$1" && cd "$1"
   }
   
   # Quick system info
   sysinfo () {
       echo "Hostname: $HOSTNAME"
       echo "User: $USER"
       echo "Date: $(date)"
       echo "Uptime: $(uptime -p)"
   }
   
   # Find files by name
   ff () {
       find . -name "*$1*" 2>/dev/null
   }
   ```

3. Reload .bashrc:
   ```bash
   source ~/.bashrc
   ```

4. Test the functions:
   ```bash
   mkcd ~/test_directory
   pwd
   cd ~
   
   sysinfo
   
   ff bashrc
   ```

**Questions to answer:**
- Why are functions better than aliases for complex operations?
- What's the advantage of defining functions in .bashrc?
- How would you share these functions with other users?

---

### Exercise 8: Debugging Functions 

**Objective:** Learn to debug function-based scripts.

**Tasks:**

1. Create a script with a deliberate bug:
   ```bash
   vim ~/bin/buggy_funcs
   ```

2. Enter:
   ```bash
   #!/bin/bash
   # Script with bugs
   
   calculate () {
       local result
       result=$((num1 + num2))
       echo $result
   }
   
   # Main - bug: wrong variable names
   number1=10
   number2=20
   
   echo "Sum: $(calculate)"
   ```

3. Run normally:
   ```bash
   chmod 755 ~/bin/buggy_funcs
   buggy_funcs
   ```

4. Run with debugging:
   ```bash
   bash -x ~/bin/buggy_funcs
   ```

5. Fix the bug and test again.

**Questions to answer:**
- What was wrong with the script?
- How did `bash -x` help identify the problem?
- What's the best way to prevent this type of bug?

---

## CHALLENGE SECTION

### Challenge 1: Top-Down Design Concepts (15 questions)

Answer the following questions:

1. **What is top-down design?**

2. **Why is top-down design particularly well-suited to shell programming?**

3. **What are shell functions?**

4. **What are the two syntactic forms for defining a shell function?**

5. **Why must function definitions appear before function calls in a script?**

6. **What is the purpose of the `return` command in a function?**

7. **What is the difference between global and local variables?**

8. **How do you declare a local variable in a shell function?**

9. **What is a stub function and why is it useful?**

10. **How can you redirect the output of a function to a file?**

11. **What naming rules apply to shell functions?**

12. **Why are local variables important for function portability?**

13. **How do functions relate to group commands in terms of redirection?**

14. **Where should you place functions that you want available in every shell session?**

15. **What advantage do shell functions have over aliases?**

---

### Challenge 2: Code Analysis (10 questions)

Analyze each code snippet and predict the output or explain the behavior:

**1. What does this script output?**
```bash
#!/bin/bash
greet () {
    echo "Hello, $1!"
}
greet "World"
greet "Bash"
```

**2. What is the value of `x` after this script runs?**
```bash
#!/bin/bash
x=5
modify () {
    x=10
}
modify
echo $x
```

**3. What is the value of `x` after this script runs?**
```bash
#!/bin/bash
x=5
modify () {
    local x=10
}
modify
echo $x
```

**4. Will this work? Why or why not?**
```bash
#!/bin/bash
say_hi
say_hi () {
    echo "Hi!"
}
```

**5. What does this output?**
```bash
#!/bin/bash
foo=0
bar () {
    local foo
    foo=1
    baz
    echo "bar: $foo"
}
baz () {
    foo=2
    echo "baz: $foo"
}
bar
echo "global: $foo"
```

**6. What's the output?**
```bash
#!/bin/bash
func1 () {
    echo "One"
    func2
    echo "Three"
}
func2 () {
    echo "Two"
}
func1
```

**7. Where does the output go?**
```bash
#!/bin/bash
report () {
    echo "Line 1"
    echo "Line 2"
}
report > output.txt
echo "Done"
```

**8. What's wrong with this function?**
```bash
my-function () {
    echo "Hello"
}
```

**9. What does this script produce?**
```bash
#!/bin/bash
counter () {
    local i
    for i in 1 2 3; do
        echo $i
    done
}
result=$(counter)
echo "Result: $result"
```

**10. What's the difference between these two?**
```bash
# Version A
func_a () {
    return
}

# Version B
func_b () {
    echo ""
    return
}
```

---

### Challenge 3: Write Functions (8 tasks)

Write functions that meet these specifications:

**Task 1: greet_user**
Write a function that:
- Takes a name as an argument
- Prints "Hello, [name]! Welcome to [HOSTNAME]"
- Uses a local variable for the greeting message

**Task 2: file_info**
Write a function that:
- Takes a filename as an argument
- Reports if the file exists
- If it exists, shows: size, permissions, type
- Uses local variables

**Task 3: is_directory**
Write a function that:
- Takes a path as an argument
- Returns 0 (success) if it's a directory
- Returns 1 (failure) if it's not
- Prints nothing (silent check)

**Task 4: count_files**
Write a function that:
- Takes a directory path as an argument
- Counts files in that directory
- Prints the count
- Handles errors gracefully

**Task 5: header**
Write a function that:
- Takes a title string as an argument
- Prints a decorative header with the title
- Uses a local variable for the decoration character

**Task 6: backup_file**
Write a function that:
- Takes a filename as an argument
- Creates a backup with timestamp in the name
- Reports success or failure
- Uses local variables for filenames

**Task 7: generate_html_section**
Write a function that:
- Takes a title and content as arguments
- Outputs an HTML section with h2 heading
- Uses here documents

**Task 8: system_status**
Write a function that combines multiple checks:
- Uses local variables
- Calls at least two helper functions
- Produces formatted output

---

### Challenge 4: Debugging Exercise

Fix all errors in this script:

```bash
#!/bin/bash
# Broken script - fix all errors

TITLE="System Report"

report-header () {
    echo "<html><head><title>$TITLE</title></head>"
}

report_body {
    echo "<body>"
    echo "<h1>$TITLE<h1>"
    echo "Generated: $(date)"
    echo "</body>"
}

report_footer () {
    echo "</html>
}

# Main
report-header
report_body
report_footer
```

**Questions:**
1. List all errors you found
2. Explain why each is an error
3. Provide the corrected script

---

### Challenge 5: Advanced Function Concepts

**Question 1:** Explain what this code does and why it works:

```bash
outer () {
    local x=1
    inner () {
        echo $x
    }
    inner
}
outer
```

**Question 2:** What's happening here?

```bash
#!/bin/bash
factorial () {
    if [ $1 -le 1 ]; then
        echo 1
    else
        local prev=$(factorial $(($1 - 1)))
        echo $(($1 * prev))
    fi
}
factorial 5
```

**Question 3:** How would you create a function that remembers values between calls?

**Question 4:** What's the difference between:
```bash
result=$(my_func)
my_func > file.txt
my_func | other_command
```

**Question 5:** How can a function indicate success or failure to the caller?

---

### Challenge 6: Design Exercise

**Scenario:** You need to create a backup script for a small business.

**Requirements:**
- Backup documents, databases, and configuration files
- Create compressed archives
- Log all operations
- Send email notification on completion
- Handle errors gracefully

**Task:**
1. Use top-down design to break this into functions
2. Draw or describe the function hierarchy
3. Write stub functions for each component
4. Explain how local variables would be used
5. Describe how you would test incrementally

---

### Challenge 7: True/False Questions (15 questions)

Mark each statement True or False:

1. Shell functions can only be defined using the `function` keyword.

2. A function must contain at least one command.

3. Functions can be called before they are defined in the script.

4. Local variables persist after the function terminates.

5. The `return` command is required in every function.

6. Functions can accept arguments like $1, $2, etc.

7. A function's output can be captured using command substitution.

8. Functions defined in .bashrc are available in all shell sessions.

9. Function names can contain hyphens.

10. Stubs are only useful for debugging, not for development.

11. Global variables cannot be accessed inside functions.

12. A function can modify a global variable even when using local variables.

13. Functions can be piped like regular commands.

14. The curly braces in function definitions are optional.

15. Functions can call other functions.

---

### Challenge 8: Code Review

Review this script and provide detailed feedback:

```bash
#!/bin/bash
x="Report"
a () {
echo "Header"
}
b () {
echo "Body: $x"
}
c () {
echo "Footer"
}
a
b
c
```

**Evaluate:**
1. Functionality - Does it work?
2. Readability - Is it easy to understand?
3. Maintainability - Can it be easily modified?
4. Best practices - What conventions are followed/violated?
5. Improvements - What would you change?

**Provide a rewritten version following all best practices.**

---

## Additional Resources

**Bash Documentation:**
- `man bash` (search for "FUNCTIONS")
- `help function`
- `help local`
- `help return`

**Online Resources:**
- Bash Guide for Beginners: https://tldp.org/LDP/Bash-Beginners-Guide/html/
- Advanced Bash Scripting Guide: https://tldp.org/LDP/abs/html/
- ShellCheck: https://www.shellcheck.net/

**Best Practices:**
- Always use `local` for function variables
- Define functions before calling them
- Use descriptive function names
- Add comments explaining function purpose
- Test incrementally using stubs
- Keep functions focused on single tasks

---

**End of Lab Guide**
