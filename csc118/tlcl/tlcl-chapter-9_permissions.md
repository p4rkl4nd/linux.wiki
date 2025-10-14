# Chapter 9: Permissions - Lab Guide

## Chapter Outline

### 1. Introduction to Multi-User Systems
- Unix-like systems are multi-user and multitasking
- Users can work simultaneously on the same computer
- Security mechanisms protect users from each other

### 2. Users, Group Members, and Everybody Else
- **User ID (uid)**: Unique number assigned to each user account
- **Group ID (gid)**: Users belong to groups for shared access
- **Others (world)**: Everyone else on the system

**Command:**
```bash
id
# Shows: uid=500(me) gid=500(me) groups=500(me)
```

### 3. Reading, Writing, and Executing
- **File Types**: Regular files (-), directories (d), symbolic links (l), character devices (c), block devices (b)
- **File Mode**: Nine characters representing permissions (rwx rwx rwx)
  - First three: Owner permissions
  - Second three: Group permissions
  - Last three: Others permissions

**Permission Attributes:**
- **r (read)**: View file contents / list directory contents
- **w (write)**: Modify file / create/delete files in directory
- **x (execute)**: Run as program / enter directory (cd)

**Example:**
```bash
ls -l
# -rw-r--r-- = owner can read/write, group can read, others can read
# drwxr-xr-x = directory with full owner access, group/others read/execute
```

### 4. chmod – Change File Mode

#### Octal Notation
Each permission set is represented by a three-digit octal number:
- **7 (rwx)** = 4+2+1 = read + write + execute
- **6 (rw-)** = 4+2 = read + write
- **5 (r-x)** = 4+1 = read + execute
- **4 (r--)** = 4 = read only
- **0 (---)** = no permissions

**Examples:**
```bash
chmod 600 foo.txt    # Owner: rw-, Group: ---, Others: ---
chmod 755 script.sh  # Owner: rwx, Group: r-x, Others: r-x
chmod 644 file.txt   # Owner: rw-, Group: r--, Others: r--
```

#### Symbolic Notation
- **Who**: u (user/owner), g (group), o (others), a (all)
- **Operation**: + (add), - (remove), = (set exactly)
- **Permission**: r, w, x

**Examples:**
```bash
chmod u+x script.sh        # Add execute for owner
chmod go-w file.txt        # Remove write for group and others
chmod a+r document.txt     # Add read for all
chmod u+x,go=rx program    # Multiple operations with comma
chmod g+s directory        # Set setgid bit
```

### 5. umask – Set Default Permissions
- Controls default permissions for newly created files
- Uses octal notation as a "mask" to remove permissions
- Common values: 0022 (removes group/other write) or 0002 (removes other write)

**Examples:**
```bash
umask              # Display current umask
umask 0022         # Set umask to 0022
> newfile.txt      # Create file to test permissions
ls -l newfile.txt  # View resulting permissions
```

**How umask works:**
```
Original file mode:  --- rw- rw- rw-
Mask (0022):         000 000 010 010
Result:              --- rw- r-- r--
```

### 6. Special Permissions

#### Setuid (4000)
- Executable runs with owner's privileges
- Commonly used for system programs
```bash
chmod u+s program
chmod 4755 program
```

#### Setgid (2000)
- Executable runs with group's privileges
- On directories: new files inherit directory's group
```bash
chmod g+s directory
chmod 2775 directory
```

#### Sticky Bit (1000)
- On directories: only file owner can delete their files
- Used for shared directories like /tmp
```bash
chmod +t directory
chmod 1777 directory
```

### 7. Changing Identities

#### su – Run Shell as Another User
```bash
su              # Become root (requires root password)
su -            # Become root with root's environment
su - username   # Become another user
exit            # Return to original user
```

#### sudo – Execute Command as Another User
```bash
sudo command         # Run single command as root
sudo -l              # List sudo privileges
sudo -u user command # Run command as specified user
```

### 8. Changing File Ownership

#### chown – Change Owner and Group
```bash
chown bob file.txt           # Change owner to bob
chown bob:users file.txt     # Change owner to bob, group to users
chown :admins file.txt       # Change only group to admins
chown -R bob:users directory # Recursively change ownership
```

#### chgrp – Change Group Ownership
```bash
chgrp music file.txt         # Change group to music
chgrp -R music directory     # Recursively change group
```

### 9. User and Group Management Commands
- **passwd**: Change user password
- **groupadd**: Create new group
- **usermod**: Modify user account (add to groups)
  - `usermod -a -G groupname username`

---

## Exercises (90-minute lab)

### Exercise 1: Understanding File Permissions (15 minutes)

**Task 1.1**: Examine existing permissions
```bash
# Navigate to your home directory
cd ~

# List files with detailed permissions
ls -l

# Identify files with different permission patterns
# Find a file with: -rw-r--r--
# Find a file with: -rwxr-xr-x
```

**Task 1.2**: Create test files
```bash
# Create a new directory for exercises
mkdir ~/permissions_lab
cd ~/permissions_lab

# Create three test files
touch file1.txt file2.txt file3.txt

# View their default permissions
ls -l
```

**Questions to answer:**
1. What are the default permissions for newly created files?
2. Who can read file1.txt?
3. Who can modify file1.txt?

---

### Exercise 2: Using chmod with Octal Notation (15 minutes)

**Task 2.1**: Practice octal permissions
```bash
# Set file1.txt to be readable/writable by owner only
chmod 600 file1.txt

# Set file2.txt to be readable by all, writable by owner only
chmod 644 file2.txt

# Set file3.txt to be fully accessible by owner, readable/executable by others
chmod 755 file3.txt

# Verify changes
ls -l
```

**Task 2.2**: Create and configure a script
```bash
# Create a simple script
echo '#!/bin/bash' > myscript.sh
echo 'echo "Hello from my script!"' >> myscript.sh

# Try to execute it
./myscript.sh    # Should fail with permission denied

# Make it executable
chmod 755 myscript.sh

# Execute it now
./myscript.sh    # Should work
```

**Questions to answer:**
1. What does chmod 600 mean in terms of rwx permissions?
2. Why did the script initially fail to execute?
3. What permissions does chmod 755 give to owner vs others?

---

### Exercise 3: Using chmod with Symbolic Notation (15 minutes)

**Task 3.1**: Add permissions
```bash
# Create new test files
touch symbolic1.txt symbolic2.txt

# Add execute permission for owner
chmod u+x symbolic1.txt

# Add write permission for group
chmod g+w symbolic1.txt

# Add read permission for all
chmod a+r symbolic2.txt

# Verify changes
ls -l
```

**Task 3.2**: Remove permissions
```bash
# Remove write permission from group and others
chmod go-w symbolic1.txt

# Remove all permissions from others
chmod o-rwx symbolic2.txt

# Verify changes
ls -l
```

**Task 3.3**: Set exact permissions
```bash
# Set group permissions to exactly read and execute
chmod g=rx symbolic1.txt

# Set multiple permissions at once
chmod u+x,g=r,o= symbolic2.txt

# Verify changes
ls -l
```

---

### Exercise 4: Working with umask (10 minutes)

**Task 4.1**: Observe umask behavior
```bash
# Check current umask
umask

# Create a test file and observe permissions
touch default_permissions.txt
ls -l default_permissions.txt
```

**Task 4.2**: Change umask
```bash
# Set umask to 0000 (no masking)
umask 0000

# Create file and check permissions
touch wide_open.txt
ls -l wide_open.txt

# Set umask to 0077 (remove all group/other permissions)
umask 0077

# Create file and check permissions
touch restricted.txt
ls -l restricted.txt

# Restore original umask
umask 0022
```

**Questions to answer:**
1. What was your original umask value?
2. How did umask 0000 affect new file creation?
3. How did umask 0077 affect new file creation?

---

### Exercise 5: Directory Permissions (15 minutes)

**Task 5.1**: Create and test directory permissions
```bash
# Create test directories
mkdir testdir1 testdir2 testdir3

# Set different permissions
chmod 700 testdir1    # Owner only
chmod 755 testdir2    # Owner full, others read/execute
chmod 750 testdir3    # Owner full, group read/execute, others none

# Verify
ls -ld testdir*
```

**Task 5.2**: Understand execute permission on directories
```bash
# Create a file inside testdir1
touch testdir1/secret.txt

# Try to list directory contents
ls testdir1             # Should work (you're the owner)

# Remove execute permission from testdir1
chmod 600 testdir1

# Try to list again
ls testdir1             # Should fail

# Try to cd into it
cd testdir1             # Should fail

# Restore permissions
chmod 700 testdir1
```

**Questions to answer:**
1. What happens when a directory doesn't have execute permission?
2. Can you list a directory without execute permission?
3. What's the minimum permission needed to cd into a directory?

---

### Exercise 6: Special Permissions - Setgid (10 minutes)

**Task 6.1**: Create a shared directory with setgid
```bash
# Create a shared directory
mkdir ~/shared_project

# Set setgid bit
chmod g+s ~/shared_project
# or: chmod 2775 ~/shared_project

# Verify (look for 's' in group execute position)
ls -ld ~/shared_project

# Create files inside
touch ~/shared_project/file1.txt
mkdir ~/shared_project/subdir

# Check group ownership
ls -l ~/shared_project/
```

**Questions to answer:**
1. What does the 's' in the permissions mean?
2. What group do new files inherit in a setgid directory?

---

### Exercise 7: Using sudo (10 minutes)

**Task 7.1**: Practice sudo commands
```bash
# Try to view a protected file
cat /etc/shadow          # Should fail

# Use sudo to view it
sudo cat /etc/shadow     # Enter password when prompted

# Check sudo privileges
sudo -l

# Run multiple commands with sudo
sudo ls -l /root
```

**Task 7.2**: Create a file in a protected location
```bash
# Try without sudo
touch /tmp/test_root.txt        # Should work
touch /root/test_root.txt       # Should fail

# Use sudo
sudo touch /root/test_root.txt  # Should work

# Check ownership
sudo ls -l /root/test_root.txt  # Owned by root
```

---

## Challenge Section

Answer the following questions based on Chapter 9 concepts:

### Conceptual Questions

1. **Explain the Unix security model**: Describe how users, groups, and others work together to control file access.

2. **Binary to octal conversion**: 
   - Convert the binary permission 110100100 to octal notation
   - What rwx permissions does this represent?

3. **Umask calculation**: If the default file creation permissions are 666 (rw-rw-rw-) and umask is 0022, what are the resulting permissions?

4. **Special permissions explanation**: Explain the difference between setuid, setgid, and the sticky bit. Give a practical use case for each.

5. **Security implications**: Why is it dangerous to run with root privileges all the time? What's the Unix/Linux solution to this problem?

### Practical Challenges

**Challenge 1: Fix Broken Permissions**
```bash
# Scenario: A user can't execute their script
# File: myscript.sh with permissions -rw-r--r--
# Fix it using chmod (provide the command)
```

**Challenge 2: Create a Collaborative Directory**
Set up a directory where:
- Two users can both create and modify files
- Files created by one user can be modified by the other
- Other users can only read files
- Describe the steps using groupadd, usermod, chmod, and chown

**Challenge 3: Decode These Permissions**
What do these permission strings mean?
1. `-rwsr-xr-x`
2. `drwxrwsr-x`
3. `drwxrwxrwt`
4. `-rw-------`

**Challenge 4: Umask Puzzle**
```bash
# Current umask: 0027
# You create a new file with: touch newfile.txt
# Question: What will the permissions be? Show your work.
```

**Challenge 5: Real-World Scenario**
You're setting up a web server directory at `/var/www/html`. The web server runs as user `www-data` and needs to read files. Your team members are in group `webdev` and need to create/edit files. Regular users should only view the site. What permissions and ownership should you set?

**Challenge 6: Permission Troubleshooting**
A user reports they can list the contents of a directory (`ls directory`) but cannot cd into it. What's the likely problem and how would you fix it?

**Challenge 7: Symbolic Notation Practice**
Write symbolic notation chmod commands for:
1. Add execute for owner, remove write from others
2. Set group to read-only, regardless of current permissions
3. Add read and write for everyone
4. Remove all permissions from others

**Challenge 8: Audit Your System**
Write commands to:
1. Find all files in your home directory with permission 777
2. Find all directories with the sticky bit set
3. Find all setuid programs on the system (requires sudo)

**Challenge 9: Script It**
Write a bash script that:
1. Creates a new directory
2. Sets it to mode 755
3. Creates three files inside with modes 644, 600, and 700
4. Lists the results

**Challenge 10: Advanced Permissions**
Explain what happens when you execute:
```bash
chmod 4755 /usr/bin/passwd
```
Why is this necessary for the passwd command to work?

---

## Additional Resources

**Key Commands Summary:**
- `id` - Display user identity
- `chmod` - Change file permissions
- `umask` - Set default file permissions
- `su` - Switch user
- `sudo` - Execute command as another user
- `chown` - Change file owner and group
- `chgrp` - Change group ownership
- `groupadd` - Create new group
- `usermod` - Modify user account
- `passwd` - Change password

**Common Permission Patterns:**
- `755` - Standard directory/executable permissions
- `644` - Standard file permissions
- `600` - Private file (owner only)
- `700` - Private directory (owner only)
- `777` - Wide open (rarely recommended)

**Tips for Success:**
1. Always use `ls -l` to verify permission changes
2. Remember: directories need execute permission to be entered
3. Test scripts with `bash scriptname.sh` before setting execute permission
4. Use symbolic notation when modifying single attributes
5. Be cautious with recursive chmod operations
6. Regular users can only change permissions on files they own