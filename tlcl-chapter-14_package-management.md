# Chapter 14: Package Management

---

### Introduction to Package Management

Package management is the method of installing and maintaining software on a Linux system. Modern Linux distributions provide repositories containing thousands of precompiled packages that can be easily installed, updated, and removed.

**Key Concepts:**
- Package files contain compressed software, metadata, and installation scripts
- Repositories are centralized storage locations for packages
- Dependencies are automatically resolved by modern package managers
- Two major packaging families: Debian (.deb) and Red Hat (.rpm)

---

### 1. Packaging Systems

#### 1.1 Major Packaging System Families

**Two Main Camps:**
- **Debian Style (.deb)**: Used by Debian, Ubuntu, Linux Mint, Raspberry Pi OS
- **Red Hat Style (.rpm)**: Used by Fedora, CentOS, Red Hat Enterprise Linux, OpenSUSE

#### 1.2 Package Management Tools

**Debian-based Systems:**
- Low-level tool: `dpkg`
- High-level tools: `apt`, `apt-get`, `aptitude`

**Red Hat-based Systems:**
- Low-level tool: `rpm`
- High-level tools: `dnf`, `yum`

**Example - Check your system type:**
```bash
# Check if using Debian-based system
cat /etc/os-release

# Check if apt is available
which apt

# Check if dnf is available
which dnf
```

---

### 2. How Package Systems Work

#### 2.1 Package Files

A package file contains:
- Compressed collection of program files
- Metadata (description, version, author)
- Pre- and post-installation scripts
- Dependency information

**Example - Examine package information:**
```bash
# Debian: Show details about a package
apt show firefox

# Red Hat: Show package information
dnf info firefox
```

#### 2.2 Repositories

Repositories contain thousands of packages maintained by distribution vendors.

**Types of repositories:**
- **Stable**: Production-ready packages
- **Testing**: Packages being tested for bugs
- **Development**: Work-in-progress packages
- **Third-party**: Independent repositories for specialized software

**Example - List configured repositories:**
```bash
# Debian: View repository sources
cat /etc/apt/sources.list
ls /etc/apt/sources.list.d/

# Red Hat: List repositories
dnf repolist
```

#### 2.3 Dependencies

Dependencies are other packages required for a package to function properly.

**Example - View package dependencies:**
```bash
# Debian: Show dependencies
apt depends vim

# Red Hat: Show dependencies
dnf deplist vim
```

---

### 3. Common Package Management Tasks

#### 3.1 Finding Packages

Search repository metadata by name or description.

**Debian Systems:**
```bash
# Update package database
sudo apt update

# Search for packages
apt search text-editor
apt search "web browser"
```

**Red Hat Systems:**
```bash
# Search for packages (auto-updates)
dnf search text-editor
dnf search "web browser"
```

#### 3.2 Installing Packages from Repository

Install packages with automatic dependency resolution.

**Debian Systems:**
```bash
# Update and install
sudo apt update
sudo apt install htop

# Install multiple packages
sudo apt install vim curl wget
```

**Red Hat Systems:**
```bash
# Install package
sudo dnf install htop

# Install multiple packages
sudo dnf install vim curl wget
```

#### 3.3 Installing from Package Files

Install downloaded .deb or .rpm files directly (without dependency resolution).

**Debian Systems:**
```bash
# Install a .deb file
sudo dpkg -i package-name.deb

# Fix any dependency issues
sudo apt install -f
```

**Red Hat Systems:**
```bash
# Install an .rpm file
sudo rpm -i package-name.rpm

# Or use dnf for better dependency handling
sudo dnf install package-name.rpm
```

#### 3.4 Removing Packages

Uninstall packages from the system.

**Debian Systems:**
```bash
# Remove package (keep configuration files)
sudo apt remove htop

# Remove package and configuration files
sudo apt purge htop

# Remove unused dependencies
sudo apt autoremove
```

**Red Hat Systems:**
```bash
# Remove package
sudo dnf erase htop

# Remove package and dependencies
sudo dnf autoremove htop
```

#### 3.5 Updating Packages

Keep the system up-to-date with the latest versions.

**Debian Systems:**
```bash
# Update package database
sudo apt update

# Upgrade all packages
sudo apt upgrade

# Full upgrade (may remove packages)
sudo apt full-upgrade
```

**Red Hat Systems:**
```bash
# Update all packages
sudo dnf update

# Update specific package
sudo dnf update firefox
```

#### 3.6 Listing Installed Packages

Display all packages installed on the system.

**Debian Systems:**
```bash
# List all installed packages
dpkg -l

# List with grep filter
dpkg -l | grep vim

# Count installed packages
dpkg -l | wc -l
```

**Red Hat Systems:**
```bash
# List all installed packages
rpm -qa

# List with grep filter
rpm -qa | grep vim

# Count installed packages
rpm -qa | wc -l
```

#### 3.7 Checking Package Status

Determine if a specific package is installed.

**Debian Systems:**
```bash
# Check if package is installed
dpkg -s vim

# Or using apt
apt list --installed vim
```

**Red Hat Systems:**
```bash
# Check if package is installed
rpm -q vim

# Or using dnf
dnf list installed vim
```

#### 3.8 Displaying Package Information

Get detailed information about installed packages.

**Debian Systems:**
```bash
# Show package details
apt show firefox

# Show installed package info
dpkg -s firefox
```

**Red Hat Systems:**
```bash
# Show package information
dnf info firefox

# Show installed package details
rpm -qi firefox
```

#### 3.9 Finding Which Package Owns a File

Identify the package that installed a specific file.

**Debian Systems:**
```bash
# Find package that owns a file
dpkg -S /usr/bin/vim

# Find package for any file
dpkg -S /etc/ssh/sshd_config
```

**Red Hat Systems:**
```bash
# Find package that owns a file
rpm -qf /usr/bin/vim

# Find package for any file
rpm -qf /etc/ssh/sshd_config
```

#### 3.10 Listing Package Contents

View all files installed by a package.

**Debian Systems:**
```bash
# List files in installed package
dpkg -L vim

# List files in package file
dpkg -c package-name.deb
```

**Red Hat Systems:**
```bash
# List files in installed package
rpm -ql vim

# List files in package file
rpm -qlp package-name.rpm
```

---

### 4. Additional Useful Commands

#### 4.1 Package History

**Debian Systems:**
```bash
# View installation history
cat /var/log/apt/history.log

# View recent installations
grep "install" /var/log/apt/history.log | tail -20
```

**Red Hat Systems:**
```bash
# View transaction history
dnf history

# View details of transaction
dnf history info 5
```

#### 4.2 Cleaning Package Cache

**Debian Systems:**
```bash
# Remove downloaded package files
sudo apt clean

# Remove only outdated packages
sudo apt autoclean
```

**Red Hat Systems:**
```bash
# Clean package cache
sudo dnf clean all

# Clean only metadata
sudo dnf clean metadata
```

---

## EXERCISES

### Setup 
1. Open a terminal window
2. Verify you have sudo privileges: `sudo -v`
3. Identify your distribution type: `cat /etc/os-release`

---

### Exercise 1: Package Search and Information 

**Objective:** Learn to search for and gather information about packages.

**Tasks:**

1. Update your package database (Debian users only):
   ```bash
   sudo apt update
   ```

2. Search for packages related to "text editor":
   ```bash
   # Debian
   apt search "text editor"
   
   # Red Hat
   dnf search "text editor"
   ```

3. Find packages containing "python3":
   ```bash
   # Debian
   apt search python3 | grep "^python3"
   
   # Red Hat
   dnf search python3 | grep "^python3"
   ```

4. Display detailed information about the `curl` package:
   ```bash
   # Debian
   apt show curl
   
   # Red Hat
   dnf info curl
   ```

5. Check if `git` is installed on your system:
   ```bash
   # Debian
   dpkg -s git
   # or
   apt list --installed git
   
   # Red Hat
   rpm -q git
   # or
   dnf list installed git
   ```

**Questions to answer:**
- How many packages match "text editor"?
- What is the current version of curl available?
- Is git already installed? If so, what version?

---

### Exercise 2: Installing and Removing Packages 

**Objective:** Practice installing and removing packages safely.

**Tasks:**

1. Install the `tree` command (a directory listing utility):
   ```bash
   # Debian
   sudo apt install tree
   
   # Red Hat
   sudo dnf install tree
   ```

2. Verify the installation by running:
   ```bash
   tree --version
   which tree
   ```

3. Test the `tree` command:
   ```bash
   tree /etc/apt  # or /etc/yum.repos.d for Red Hat
   ```

4. Install multiple packages at once (`htop` and `ncdu`):
   ```bash
   # Debian
   sudo apt install htop ncdu
   
   # Red Hat
   sudo dnf install htop ncdu
   ```

5. Verify both are installed:
   ```bash
   htop --version
   ncdu --version
   ```

6. Remove the `ncdu` package:
   ```bash
   # Debian
   sudo apt remove ncdu
   
   # Red Hat
   sudo dnf erase ncdu
   ```

7. Verify removal:
   ```bash
   which ncdu  # Should return nothing
   ```

8. Remove unused dependencies (Debian):
   ```bash
   sudo apt autoremove
   ```

**Questions to answer:**
- How many additional packages were installed with `htop`?
- Did `autoremove` find any unused packages to remove?

---

### Exercise 3: Package Dependencies 

**Objective:** Understand and explore package dependencies.

**Tasks:**

1. View dependencies for the `firefox` package:
   ```bash
   # Debian
   apt depends firefox
   
   # Red Hat
   dnf deplist firefox
   ```

2. View reverse dependencies (packages that depend on a package):
   ```bash
   # Debian
   apt rdepends bash
   
   # Red Hat
   dnf repoquery --whatrequires bash
   ```

3. Check what would be installed if you installed a package (simulate):
   ```bash
   # Debian
   apt install --simulate gimp
   
   # Red Hat
   dnf install --assumeno gimp
   ```

4. View the dependency tree for `vim`:
   ```bash
   # Debian
   apt-cache depends --recurse --no-recommends --no-suggests \
     --no-conflicts --no-breaks --no-replaces --no-enhances vim
   
   # Red Hat
   dnf repoquery --requires --resolve vim
   ```

**Questions to answer:**
- How many packages would be installed with GIMP?
- Name three direct dependencies of Firefox.
- How many packages depend on bash?

---

### Exercise 4: Finding Package Information 

**Objective:** Learn to identify which package owns files and list package contents.

**Tasks:**

1. Find which package owns the `ls` command:
   ```bash
   # Debian
   dpkg -S /bin/ls
   
   # Red Hat
   rpm -qf /bin/ls
   ```

2. Find which package provides the `ssh` client:
   ```bash
   # Debian
   dpkg -S /usr/bin/ssh
   
   # Red Hat
   rpm -qf /usr/bin/ssh
   ```

3. List all files installed by the `bash` package:
   ```bash
   # Debian
   dpkg -L bash
   
   # Red Hat
   rpm -ql bash
   ```

4. Count how many files are in the `bash` package:
   ```bash
   # Debian
   dpkg -L bash | wc -l
   
   # Red Hat
   rpm -ql bash | wc -l
   ```

5. Find configuration files for `ssh`:
   ```bash
   # Debian
   dpkg -L openssh-client | grep "\.conf"
   
   # Red Hat
   rpm -ql openssh-clients | grep "\.conf"
   ```

6. Search for all packages that have "python" in their installed files:
   ```bash
   # Debian
   dpkg -S python | head -20
   
   # Red Hat
   rpm -qa | grep python | head -20
   ```

**Questions to answer:**
- What package provides the `ls` command?
- How many files does the bash package install?
- Where is the ssh client configuration file located?

---

### Exercise 5: System Updates and Maintenance 

**Objective:** Learn to update packages and maintain your system.

**Tasks:**

1. Check for available updates (don't install yet):
   ```bash
   # Debian
   sudo apt update
   apt list --upgradable
   
   # Red Hat
   dnf check-update
   ```

2. View the number of upgradable packages:
   ```bash
   # Debian
   apt list --upgradable | wc -l
   
   # Red Hat
   dnf check-update | wc -l
   ```

3. Simulate an upgrade (don't actually upgrade):
   ```bash
   # Debian
   apt upgrade --simulate
   
   # Red Hat
   dnf upgrade --assumeno
   ```

4. View package installation history:
   ```bash
   # Debian
   grep "install " /var/log/apt/history.log | tail -10
   
   # Red Hat
   dnf history list | head -20
   ```

5. Check disk space used by package cache:
   ```bash
   # Debian
   du -sh /var/cache/apt/archives
   
   # Red Hat
   du -sh /var/cache/dnf
   ```

**Questions to answer:**
- How many packages have available updates?
- What was the last package you installed?
- How much disk space is the package cache using?

---

### Exercise 6: Advanced Package Queries 

**Objective:** Master advanced package management queries.

**Tasks:**

1. List all packages installed in the last 7 days:
   ```bash
   # Debian
   grep "install " /var/log/apt/history.log | \
     grep "$(date --date='7 days ago' '+%Y-%m-%d')" -A 1000
   
   # Red Hat
   dnf history list last-7d
   ```

2. Find the 10 largest installed packages:
   ```bash
   # Debian
   dpkg-query -Wf '${Installed-Size}\t${Package}\n' | \
     sort -rn | head -10
   
   # Red Hat
   rpm -qa --queryformat '%{SIZE} %{NAME}\n' | \
     sort -rn | head -10
   ```

3. Count total installed packages:
   ```bash
   # Debian
   dpkg -l | grep "^ii" | wc -l
   
   # Red Hat
   rpm -qa | wc -l
   ```

4. List all packages with "lib" in the name:
   ```bash
   # Debian
   dpkg -l | grep "^ii" | grep "lib" | wc -l
   
   # Red Hat
   rpm -qa | grep "lib" | wc -l
   ```

5. Find packages that were manually installed (not dependencies):
   ```bash
   # Debian
   apt-mark showmanual | head -20
   
   # Red Hat
   dnf history userinstalled | head -20
   ```

**Questions to answer:**
- How many total packages are installed on your system?
- What is the largest installed package?
- How many library packages are installed?

---

### Exercise 7: Package Troubleshooting 

**Objective:** Learn basic package troubleshooting techniques.

**Tasks:**

1. Check for broken packages:
   ```bash
   # Debian
   sudo apt check
   
   # Red Hat
   sudo dnf check
   ```

2. Fix any broken dependencies (if needed):
   ```bash
   # Debian
   sudo apt install -f
   
   # Red Hat
   sudo dnf reinstall package_name
   ```

3. Verify installed packages integrity:
   ```bash
   # Debian
   sudo debsums -c
   
   # Red Hat
   sudo rpm -Va
   ```

4. Reconfigure a package (Debian only):
   ```bash
   sudo dpkg-reconfigure tzdata
   ```

**Questions to answer:**
- Are there any broken packages on your system?
- Did the integrity check find any issues?

---

## CHALLENGE SECTION

### Challenge 1: Package Management Concepts (15 questions)

Answer the following questions based on Chapter 14:

1. **What are the two major packaging system families in Linux?**

2. **What is the difference between a low-level and high-level package management tool?**

3. **Name the low-level tool for Debian-based systems and one for Red Hat-based systems.**

4. **What are package repositories and why are they important?**

5. **What is a package dependency? How do modern package managers handle dependencies?**

6. **What information is contained in a package file besides the actual program files?**

7. **Why is it recommended to use `apt install` instead of `dpkg -i` for installing packages?**

8. **What is the purpose of the `apt update` command?**

9. **What is the difference between `apt remove` and `apt purge`?**

10. **On a Debian system, what file(s) contain the list of configured repositories?**

11. **What does `apt autoremove` do?**

12. **How can you find which package installed a specific file on your system?**

13. **What is the purpose of package metadata?**

14. **What are "testing" and "development" repositories used for?**

15. **Why do package operations require superuser privileges?**

---

### Challenge 2: Command Identification (10 questions)

Match the task with the correct command:

**Tasks:**
A. Search for a package named "editor"  
B. Install the package "vim"  
C. Remove the package "nano"  
D. Update all packages on the system  
E. List all installed packages  
F. Check if package "curl" is installed  
G. Find which package owns `/bin/ls`  
H. List files installed by package "bash"  
I. Show information about package "git"  
J. Update the package database  

**Commands (Debian):**
1. `sudo apt update`
2. `sudo apt install vim`
3. `apt search editor`
4. `sudo apt remove nano`
5. `dpkg -l`
6. `dpkg -s curl`
7. `dpkg -S /bin/ls`
8. `dpkg -L bash`
9. `apt show git`
10. `sudo apt upgrade`

Write your answers in the format: A-3, B-2, etc.

---

### Challenge 3: Practical Scenarios (5 scenarios)

Provide the command(s) needed for each scenario:

**Scenario 1:** You need to install a package called "ffmpeg" on a Debian-based system. What commands do you run? (Consider updating first)

**Scenario 2:** You've downloaded a .deb file called "slack-desktop-4.0.2-amd64.deb" from the internet. What command installs it? What if there are dependency problems?

**Scenario 3:** Your colleague mentions using the command `/usr/local/bin/myapp`, but you don't know which package provides it. How do you find out?

**Scenario 4:** You want to remove the package "gimp" and all its configuration files completely. What command do you use?

**Scenario 5:** You want to see a list of all packages that have updates available but not install them yet. What commands do you use?

---

### Challenge 4: Debugging Exercise

**Scenario:** A user reports the following problems. For each, explain what might be wrong and what commands you would use to diagnose and fix the issue.

**Problem 1:**
```
User: "I tried to install a program but got an error about unmet dependencies."
Error: "The following packages have unmet dependencies:
  package-name : Depends: libfoo but it is not going to be installed"
```

**Your diagnosis and solution:**

---

**Problem 2:**
```
User: "I ran 'apt upgrade' but nothing happened."
Output showed: "0 upgraded, 0 newly installed, 0 to remove and 0 not upgraded."
```

**Your diagnosis and solution:**

---

**Problem 3:**
```
User: "I can't find a package I know exists. I searched for 'chrome' but found nothing."
```

**Your diagnosis and solution:**

---

### Challenge 5: Advanced Tasks

Complete these advanced package management tasks:

**Task 1: Package Analysis**
Write a series of commands that will:
- List all installed packages
- Filter for packages with "python" in the name
- Count how many there are
- Show the total installed size of these packages

**Task 2: Dependency Chain**
Find and document the complete dependency chain for the package "firefox" (at least 3 levels deep). Show which packages it depends on, and what those packages depend on.

**Task 3: System Audit**
Create a report showing:
- Total number of installed packages
- Total disk space used by installed packages
- Number of packages with available updates
- The 5 largest packages installed
- Packages installed in the last 24 hours

**Task 4: Repository Investigation**
Answer the following:
- How many repositories are configured on your system?
- What are their names and URLs?
- How can you temporarily disable a repository?
- How can you add a new repository?

---

### Challenge 6: True/False Questions (10 questions)

Mark each statement as True or False and explain why:

1. You must always run `apt update` before installing any package.

2. The `dpkg` command can automatically resolve and install dependencies.

3. Using `rpm -i` is the recommended way to install packages on Red Hat systems.

4. Configuration files are always removed when you use `apt remove`.

5. All Linux distributions use the same package management system.

6. Package repositories contain source code for all packages.

7. Superuser privileges are required to search for packages in repositories.

8. The `apt upgrade` command can add or remove packages.

9. You can install multiple packages with a single `apt install` command.

10. Third-party repositories are always safe to use.

---

### Challenge 7: Create Your Own Cheat Sheet

Create a one-page cheat sheet that includes:
- The 10 most essential package management commands for your distribution
- A brief description of what each command does
- At least one practical example for each command
- A "troubleshooting" section with common problems and solutions

---

---

## Additional Resources

- Man pages: `man apt`, `man dpkg`, `man dnf`, `man rpm`
- Debian Package Management: https://www.debian.org/doc/manuals/debian-reference/ch02.en.html
- Red Hat Package Management: https://access.redhat.com/documentation/
- Ubuntu Package Management: https://help.ubuntu.com/community/AptGet/Howto

---

**End of Lab Guide**
