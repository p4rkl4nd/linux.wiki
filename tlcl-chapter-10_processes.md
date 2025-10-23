# Lab: Chapter 10 - Processes

**Objectives:** Understand Linux process management, learn to view, control, and manage processes using command-line tools

## Chapter Outline

---

### 1. Introduction to Processes
- **What is a Process?**
  - Modern multitasking operating systems
  - How Linux manages multiple programs
  - Process as a fundamental unit of execution

- **Process Hierarchy**
  - Parent and child processes
  - `init` process (PID 1)
  - `systemd` and system services
  - Daemon programs

- **Process Attributes**
  - Process ID (PID)
  - Parent Process ID (PPID)
  - User and group ownership
  - Memory allocation
  - Process state

---

### 2. Viewing Processes

#### 2.1 The `ps` Command
- **Basic usage:**
  ```bash
  ps
  ```
  Shows processes in current terminal session

- **Common options:**
  ```bash
  ps x          # Show all user's processes
  ps aux        # Show all processes (BSD style)
  ps -ef        # Show all processes (Unix style)
  ps uw PID     # Detailed view of specific process
  ```

- **Understanding ps output:**
  - `PID` - Process ID
  - `TTY` - Controlling terminal
  - `STAT` - Process state
  - `TIME` - CPU time consumed
  - `COMMAND` - Command name
  - `%CPU` - CPU usage percentage
  - `%MEM` - Memory usage percentage
  - `VSZ` - Virtual memory size
  - `RSS` - Resident set size (physical RAM usage)

---

#### 2.2 Process States
| State | Meaning |
|-------|---------|
| `R` | Running or ready to run |
| `S` | Sleeping (waiting for event) |
| `D` | Uninterruptible sleep (waiting for I/O) |
| `T` | Stopped |
| `Z` | Zombie (terminated but not cleaned up) |
| `<` | High priority (less nice) |
| `N` | Low priority (nice) |

---

#### 2.3 Dynamic Process Viewing with `top`
```bash
top
```
- Real-time process monitoring
- Interactive commands in `top`:
  - `h` - Help
  - `q` - Quit
  - `M` - Sort by memory usage
  - `P` - Sort by CPU usage
  - `k` - Kill a process
  - `r` - Renice a process

---

### 3. Controlling Processes

---
#### 3.1 Job Control Basics
- **Foreground vs Background**
  - Foreground: receives keyboard input
  - Background: runs without terminal interaction

#### 3.2 Interrupting a Process
```bash
Ctrl-C
```
- Sends `INT` signal
- Politely asks program to terminate

#### 3.3 Running Processes in Background
```bash
command &                    # Start in background
xlogo &                      # Example
[1] 28236                    # Job number and PID
```

#### 3.4 Job Control Commands
```bash
jobs                         # List active jobs
fg %1                        # Bring job 1 to foreground
bg %1                        # Resume job 1 in background
```

#### 3.5 Stopping (Pausing) a Process
```bash
Ctrl-Z
```
- Sends `TSTP` signal
- Stops process without terminating
- Can be resumed with `fg` or `bg`

#### 3.6 Process Priority (Niceness)
- **Understanding niceness:**
  - Range: -20 (highest priority) to 19 (lowest priority)
  - Default: 0
  - Only superuser can increase priority (decrease niceness)

- **Using `nice`:**
  ```bash
  nice -n 10 command          # Start with lower priority
  sudo nice -n -10 command    # Start with higher priority
  ```

- **Using `renice`:**
  ```bash
  renice -n 19 PID            # Change priority of running process
  ```

### 4. Signals

#### 4.1 What are Signals?
- Inter-process communication mechanism
- OS way of communicating with programs
- Programs can listen and respond to signals

#### 4.2 Common Signals
| Number | Name | Meaning |
|--------|------|---------|
| 1 | `HUP` | Hangup - terminal disconnect or daemon reload |
| 2 | `INT` | Interrupt (Ctrl-C) |
| 9 | `KILL` | Force kill (cannot be caught) |
| 15 | `TERM` | Terminate (graceful shutdown) |
| 18 | `CONT` | Continue stopped process |
| 19 | `STOP` | Stop process (cannot be caught) |
| 20 | `TSTP` | Terminal stop (Ctrl-Z) |

#### 4.3 Sending Signals with `kill`
```bash
kill PID                     # Send TERM signal (default)
kill -1 PID                  # Send HUP signal
kill -9 PID                  # Send KILL signal (force kill)
kill -15 PID                 # Send TERM signal (explicit)
kill %1                      # Kill job 1
```

- **Viewing available signals:**
  ```bash
  kill -l                    # List all signals
  ```

#### 4.4 Using `killall`
```bash
killall process_name         # Kill all processes by name
killall -9 firefox          # Force kill all Firefox processes
```

#### 4.5 Hangup Immunity with `nohup`
```bash
nohup command &              # Run immune to hangup signal
nohup ./long_script.sh &     # Continues after logout
```
- Output redirected to `nohup.out`
- Useful for long-running tasks

### 5. System Shutdown Commands

```bash
halt                         # Halt the system
poweroff                     # Power off the system
reboot                       # Reboot the system
shutdown -h now              # Shutdown immediately
shutdown -r +5               # Reboot in 5 minutes
shutdown -h 20:00            # Shutdown at 8:00 PM
```

### 6. Additional Process Commands

```bash
pstree                       # Display process tree
pgrep pattern                # Find processes by name
pkill pattern                # Kill processes by name
pidof program                # Find PID of running program
```

---

## Exercises (60 minutes)

### Exercise 1: Process Exploration (10 minutes)

1. View your current processes:
   ```bash
   ps
   ```

2. View all your processes with extended information:
   ```bash
   ps x
   ```

3. View all system processes with detailed information:
   ```bash
   ps aux
   ```

4. Find your current shell's PID:
   ```bash
   echo $$
   ps uw $$
   ```

5. Count how many processes are running on your system:
   ```bash
   ps aux | wc -l
   ```

6. Find all processes owned by your user:
   ```bash
   ps -u $USER
   ```

**Questions:**
- What is your shell's PID?
- How many total processes are running?
- What is the oldest process on the system?

### Exercise 2: Using `top` (10 minutes)

1. Launch `top`:
   ```bash
   top
   ```

2. While in `top`, perform these tasks:
   - Press `M` to sort by memory usage
   - Press `P` to sort by CPU usage
   - Press `1` to show individual CPU cores
   - Press `h` to see help
   - Press `q` to quit

3. Run `top` in batch mode to capture one snapshot:
   ```bash
   top -b -n 1 | head -20
   ```

**Questions:**
- What process is using the most memory?
- What process is using the most CPU?
- How much total memory is being used?

### Exercise 3: Background Jobs and Job Control (15 minutes)

1. Start a simple background process:
   ```bash
   sleep 300 &
   ```

2. List your jobs:
   ```bash
   jobs
   ```

3. Start multiple background processes:
   ```bash
   sleep 400 &
   sleep 500 &
   jobs
   ```

4. Bring the first job to foreground:
   ```bash
   fg %1
   ```

5. Stop it with Ctrl-Z, then resume it in background:
   ```bash
   # Press Ctrl-Z
   bg %1
   jobs
   ```

6. Create a foreground process and practice stopping it:
   ```bash
   sleep 200
   # Press Ctrl-Z to stop
   jobs
   bg
   jobs
   ```

7. Start a long-running command in the background:
   ```bash
   (for i in {1..100}; do echo "Loop $i"; sleep 1; done) &
   ```

8. Monitor it:
   ```bash
   jobs
   ps x | grep sleep
   ```

**Questions:**
- What is the job number of each background process?
- What happens when you bring a background job to foreground?
- Can you interrupt a background process with Ctrl-C?

### Exercise 4: Process Termination (10 minutes)

1. Start a test process:
   ```bash
   sleep 1000 &
   ```

2. Find its PID:
   ```bash
   jobs -l
   # or
   ps x | grep sleep
   ```

3. Kill the process using its PID:
   ```bash
   kill PID_NUMBER
   ```

4. Verify it's terminated:
   ```bash
   jobs
   ps x | grep sleep
   ```

5. Start multiple sleep processes:
   ```bash
   sleep 2000 &
   sleep 2000 &
   sleep 2000 &
   ```

6. Kill all sleep processes at once:
   ```bash
   killall sleep
   ```

7. Practice force killing:
   ```bash
   sleep 3000 &
   kill -9 $(jobs -p | head -1)
   ```

**Questions:**
- What's the difference between `kill` and `kill -9`?
- When should you use `kill -9`?
- How can you kill a process by name instead of PID?

### Exercise 5: Process Priority (10 minutes)

1. Start a process with low priority:
   ```bash
   nice -n 10 sleep 1000 &
   ```

2. Check its niceness:
   ```bash
   ps -l | grep sleep
   ```
   Look at the `NI` column.

3. Start another process with default priority:
   ```bash
   sleep 1000 &
   ```

4. Compare their niceness values:
   ```bash
   ps -l | grep sleep
   ```

5. Change the priority of a running process:
   ```bash
   # Get PID of one sleep process
   renice -n 15 PID
   ps -l | grep sleep
   ```

6. Try to increase priority (will fail for regular user):
   ```bash
   renice -n -5 PID
   ```

7. Try as superuser (if available):
   ```bash
   sudo renice -n -5 PID
   ps -l | grep sleep
   ```

**Questions:**
- What is the niceness value range?
- Can regular users increase process priority?
- When would you want to use `nice` or `renice`?

### Exercise 6: Hangup Immunity with `nohup` (5 minutes)

1. Create a test script:
   ```bash
   cat > test_script.sh << 'EOF'
   #!/bin/bash
   for i in {1..60}; do
       echo "Second $i: $(date)"
       sleep 1
   done
   EOF
   chmod +x test_script.sh
   ```

2. Run it with `nohup`:
   ```bash
   nohup ./test_script.sh &
   ```

3. Check the output file:
   ```bash
   tail -f nohup.out
   ```
   Press Ctrl-C to stop tailing.

4. List the background job:
   ```bash
   jobs
   ps x | grep test_script
   ```

5. Clean up:
   ```bash
   killall -9 test_script.sh
   rm nohup.out test_script.sh
   ```

**Questions:**
- Where does `nohup` redirect output?
- When is `nohup` useful?
- Does the process survive terminal disconnection?

### Exercise 7: Advanced Process Management (10 minutes)

1. View process tree:
   ```bash
   pstree
   pstree -p     # Show PIDs
   pstree -u     # Show users
   ```

2. Find processes by name:
   ```bash
   pgrep bash
   pgrep -u $USER
   pgrep -l bash    # Show names too
   ```

3. Find PID of current shell:
   ```bash
   pidof bash
   pgrep -u $USER bash
   ```

4. Create a process hierarchy:
   ```bash
   bash -c 'sleep 1000 & sleep 1000 & sleep 1000 & wait' &
   ```

5. View the process tree for your user:
   ```bash
   pstree -p $USER
   ```

6. Kill the entire process group:
   ```bash
   pkill -u $USER sleep
   ```

**Questions:**
- How does `pstree` help visualize process relationships?
- What's the difference between `pgrep` and `ps aux | grep`?
- How can you kill all processes from a specific script?

---

## Challenge Questions (30 minutes)

### Section A: Conceptual Understanding

1. **Process Lifecycle:**
   - Explain the lifecycle of a process from creation to termination.
   - What role does `init` (or `systemd`) play in process management?
   - What is a zombie process and how does it occur?

2. **Process States:**
   - Describe each process state (R, S, D, T, Z).
   - Why might a process be in "D" (uninterruptible sleep) state?
   - Can you kill a process in "D" state with `kill -9`? Why or why not?

3. **Foreground vs Background:**
   - What's the difference between foreground and background processes?
   - Why can't you use Ctrl-C to stop a background process?
   - How does the shell know which process is in the foreground?

4. **Signals:**
   - Why does the `KILL` signal (9) always terminate a process?
   - When should you use `TERM` (15) instead of `KILL` (9)?
   - What happens when a daemon receives a `HUP` signal?
   - Why might a process ignore certain signals?

5. **Process Priority:**
   - Explain the concept of "niceness" in Linux.
   - Why can only the superuser decrease niceness (increase priority)?
   - How does niceness affect system performance?

### Section B: Practical Scenarios

6. **Troubleshooting Scenario 1:**
   You have a web application that has become unresponsive. When you try `kill PID`, nothing happens.
   - What steps would you take to diagnose the problem?
   - What commands would you use?
   - How would you safely terminate the process?

7. **Troubleshooting Scenario 2:**
   Your system is running slowly. You suspect a process is consuming too many resources.
   - What commands would you use to identify the problematic process?
   - How would you determine if it's CPU or memory causing the issue?
   - What actions could you take to resolve it?

8. **Resource Management:**
   You need to run a long compilation job that will take several hours, but you don't want it to impact other users.
   - What command would you use to start it?
   - How would you ensure it continues if you log out?
   - How would you monitor its progress remotely?

9. **System Administration:**
   After updating a configuration file for the Apache web server, you need to reload it without stopping the service.
   - What signal should you send to the Apache process?
   - What command would you use?
   - Why is this better than killing and restarting the process?

10. **Security Scenario:**
    You notice suspicious processes running under your username that you didn't start.
    - What commands would you use to investigate?
    - How would you terminate all suspicious processes?
    - What information should you gather before killing them?

### Section C: Command Mastery

11. **Command Construction:**
    Write a single command line that:
    - Finds all processes containing "python" in their command line
    - Displays only the PID and command
    - Sorts by CPU usage

12. **Process Monitoring:**
    Create a command that:
    - Runs `top` in batch mode
    - Captures only the top 5 processes by memory
    - Saves the output to a file with timestamp
    - Runs every 5 minutes (describe the command, don't actually schedule it)

13. **Cleanup Script:**
    Write a bash script that:
    - Finds all sleep processes older than 1 hour
    - Asks for confirmation before killing them
    - Logs the killed processes to a file

### Section D: Analysis Questions

14. **Process Hierarchy Analysis:**
    Run `pstree -p` on your system:
    - What is the parent process of your shell?
    - Identify three daemon processes and explain their purpose.
    - Why do some processes have many children?

15. **Performance Analysis:**
    Using `top` or `ps`:
    - What's the difference between VSZ and RSS?
    - Why might VSZ be much larger than RSS?
    - What does a high %wa (wait) value indicate?

16. **Job Control Strategy:**
    You're working on multiple tasks simultaneously. Describe your strategy for:
    - Running a compile job that takes 30 minutes
    - Editing configuration files
    - Monitoring log files
    - Searching through large directories
    
    Explain which tasks you'd background, which you'd foreground, and why.

### Section E: Advanced Challenges

17. **Signal Handling:**
    Research and explain:
    - How would you make a bash script trap and handle the TERM signal?
    - What's the difference between `kill -STOP` and `kill -TSTP`?
    - Can a process catch and ignore the KILL signal? Explain.

18. **Process Investigation:**
    A user reports their command is "hanging." Using only `ps` and related commands:
    - How would you determine if it's actually running or stuck?
    - What process state would indicate different types of problems?
    - How can you see what system call it's waiting on?

19. **Multi-User Environment:**
    On a shared system with multiple users:
    - How can you see all processes without seeing other users' processes?
    - What happens if you try to kill another user's process?
    - How would a system administrator safely kill a user's runaway process?

20. **Real-World Application:**
    Design a monitoring solution that:
    - Detects when a critical process dies
    - Automatically restarts it
    - Sends an alert
    - Logs the incident
    
    Describe the commands and logic you would use.

---

## Lab Summary

### Key Takeaways:
1. Processes are the fundamental unit of program execution in Linux
2. Multiple tools exist for viewing processes (`ps`, `top`, `pstree`)
3. Job control allows managing foreground and background processes
4. Signals provide a mechanism for process communication and control
5. Process priority affects CPU scheduling
6. Understanding process states helps troubleshooting
7. Different signals serve different purposes (graceful vs forced termination)

### Commands Mastered:
- `ps`, `top`, `jobs`, `fg`, `bg`
- `kill`, `killall`, `nice`, `renice`
- `nohup`, `pgrep`, `pkill`, `pidof`, `pstree`

### Best Practices:
1. Always try graceful termination (TERM) before force kill (KILL)
2. Use `nice` for resource-intensive background tasks
3. Monitor processes regularly to catch problems early
4. Use `nohup` for long-running tasks in remote sessions
5. Understand process states before attempting to kill
6. Be cautious with `kill -9` - it prevents cleanup

---

## Additional Resources

- `man ps` - Detailed ps command documentation
- `man top` - Interactive process viewer manual
- `man kill` - Signal sending documentation
- `man 7 signal` - Complete signal reference
- `/proc` filesystem - Real-time process information

---

**End of Lab**
