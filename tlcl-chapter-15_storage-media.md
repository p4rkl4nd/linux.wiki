# Chapter 15: Storage Media

---

### Introduction to Storage Media Management

Linux provides powerful capabilities for handling storage devices including physical hard disks, network storage, and virtual storage devices. This chapter covers essential tools for managing storage at the device level.

**Key Commands Covered:**
- `mount` – Mount a file system
- `umount` – Unmount a file system  
- `parted` – Partition manipulation program
- `mkfs` – Create a file system
- `fsck` – Check and repair a file system
- `dd` – Convert and copy a file
- `genisoimage` – Create an ISO 9660 image file
- `wodim` – Write data to optical storage media
- `sha256sum` – Compute and check SHA256 checksums

---

### 1. Mounting and Unmounting Storage Devices

#### 1.1 Understanding the Linux File System Tree

Unlike Windows (C:\, D:\, etc.), Linux maintains a single file system tree with devices attached at various points (mount points).

**Key Concept:** Mounting is the process of attaching a storage device to the file system tree, making it accessible to the operating system.

#### 1.2 The /etc/fstab File

The `/etc/fstab` (file system table) lists devices to be mounted at boot time.

**Example /etc/fstab entry:**
```
LABEL=/12  /  ext4  defaults  1  1
```

**Field Structure:**
1. **Device** – Device identifier (e.g., `/dev/sda1` or `LABEL=/boot`)
2. **Mount Point** – Directory where device is attached (e.g., `/`, `/home`)
3. **File System Type** – Format type (e.g., `ext4`, `vfat`, `ntfs`)
4. **Options** – Mount options (e.g., `defaults`, `ro`, `noexec`)
5. **Frequency** – Backup frequency for `dump` command
6. **Order** – Check order for `fsck` command

**View your fstab:**
```bash
cat /etc/fstab
```

#### 1.3 Viewing Mounted File Systems

**List all mounted file systems:**
```bash
mount
# or for cleaner output on Ubuntu
mount | grep -v snap
```

**Filter by device type:**
```bash
# Show only /dev/sd* devices
mount | grep /dev/sd

# Show disk usage of mounted filesystems
df -h
```

**Example output interpretation:**
```
/dev/sda2 on / type ext4 (rw,relatime,errors=remount-ro)
```
- Device: `/dev/sda2`
- Mount point: `/` (root)
- Type: `ext4`
- Options: Read-write, relative atime, remount read-only on errors

#### 1.4 Mounting a Device

**Basic mount syntax:**
```bash
sudo mount device_name mount_point
```

**Example - Mount a USB drive:**
```bash
# Create a mount point
sudo mkdir /mnt/usb

# Mount the device
sudo mount /dev/sdc1 /mnt/usb

# Verify it's mounted
df -h | grep usb
ls /mnt/usb
```

**Mount with specific options:**
```bash
# Mount as read-only
sudo mount -o ro /dev/sdc1 /mnt/usb

# Mount with specific file system type
sudo mount -t vfat /dev/sdc1 /mnt/usb
```

#### 1.5 Unmounting a Device

**Basic unmount syntax:**
```bash
sudo umount device_or_mount_point
```

**Examples:**
```bash
# Unmount by device
sudo umount /dev/sdc1

# Unmount by mount point
sudo umount /mnt/usb

# Force unmount (if busy)
sudo umount -l /mnt/usb  # lazy unmount
```

**Important:** Always unmount devices before physically removing them to prevent data corruption!

---

### 2. Determining Device Names

#### 2.1 Linux Storage Device Naming Patterns

**Common device naming patterns:**

| Pattern | Device Type |
|---------|-------------|
| `/dev/fd*` | Floppy disk drives |
| `/dev/hd*` | IDE (PATA) disks (older systems) |
| `/dev/sd*` | SCSI/SATA disks, USB drives, flash drives |
| `/dev/sr*` | Optical drives (CD/DVD) |
| `/dev/nvme*` | NVMe solid-state drives |

**Partition numbering:**
- `/dev/sda` – Entire first disk
- `/dev/sda1` – First partition on first disk
- `/dev/sda2` – Second partition on first disk

**Convenience links:**
```bash
ls -l /dev/cdrom /dev/dvd
# Often symbolic links to actual device files
```

#### 2.2 Using lsblk to View Block Devices

The `lsblk` command lists all block devices in a tree format.

**Basic usage:**
```bash
lsblk
```

**Example output:**
```
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 111.8G  0 disk 
├─sda1   8:1    0   976M  0 part /boot/efi
└─sda2   8:2    0 110.8G  0 part /
sdb      8:16   0 931.5G  0 disk 
└─sdb1   8:17   0 931.5G  0 part /home
sr0     11:0    1  1024M  0 rom
```

**Useful lsblk options:**
```bash
# Show file system information
lsblk -f

# Show size in bytes
lsblk -b

# Include empty devices
lsblk -a

# List specific device
lsblk /dev/sda
```

#### 2.3 Real-time Device Detection

**Method 1: Using tail -f on system logs**
```bash
# Monitor system log
sudo tail -f /var/log/syslog
# Insert device and watch for messages
# Press Ctrl-C to stop
```

**Method 2: Using journalctl (systemd systems)**
```bash
# Follow the system journal
sudo journalctl -f
# Insert device and watch for kernel messages
# Press Ctrl-C to stop
```

**Look for lines like:**
```
kernel: sd 6:0:0:0: [sdc] Attached SCSI removable disk
```

---

### 3. Creating New File Systems

⚠️ **WARNING:** The following operations will DESTROY ALL DATA on the target device. Triple-check device names before proceeding!

#### 3.1 Partitioning with parted

The `parted` program allows low-level disk partitioning.

**Start parted:**
```bash
# Unmount the device first
sudo umount /dev/sdd1

# Launch parted (replace sdd with your device)
sudo parted /dev/sdd
```

**Common parted commands:**

**View help:**
```
(parted) help
```

**Print partition table:**
```
(parted) print
```

**Example output:**
```
Model: WDC WD25 00BEVT-00A0RT0 (scsi)
Disk /dev/sdd: 250GB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Number  Start   End     Size    Type     File system  Flags
1       1049kB  250GB   250GB   primary  fat32        lba
```

**Delete a partition:**
```
(parted) rm 1
```

**Create a new partition:**
```
(parted) mkpart
Partition type? primary/extended? primary
File system type? [ext2]? ext4
Start? 1
End? 120000
```

**Exit parted:**
```
(parted) quit
```

**Complete partition example:**
```bash
sudo parted /dev/sdd
(parted) print                    # View current layout
(parted) rm 1                     # Delete partition 1
(parted) mkpart                   # Create first partition
  primary
  ext4
  1
  120000
(parted) mkpart                   # Create second partition
  primary
  ntfs
  120001
  240000
(parted) print                    # Verify changes
(parted) quit
```

**Verify partitions:**
```bash
lsblk
```

#### 3.2 Creating File Systems with mkfs

The `mkfs` command formats partitions with specific file systems.

**General syntax:**
```bash
sudo mkfs -t filesystem_type -L volume_label device
```

**Create ext4 file system:**
```bash
sudo mkfs -t ext4 -L MyLinuxDisk /dev/sdd1
```

**Example output:**
```
Creating filesystem with 29296640 4k blocks and 7331840 inodes
Filesystem UUID: 3365d135-d8d9-4b93-a57a-ec3567c8548a
Allocating group tables: done
Writing inode tables: done
Creating journal (131072 blocks): done
Writing superblocks and filesystem accounting information: done
```

**Create NTFS file system:**
```bash
sudo mkfs -t ntfs --quick -L MyWindowsDisk /dev/sdd2
```

**Create FAT32 file system:**
```bash
sudo mkfs -t vfat -n USBDRIVE /dev/sdc1
```

**Common file system types:**
- `ext4` – Linux native (recommended)
- `ext3` – Older Linux file system
- `vfat` – FAT32 (Windows/Linux compatible)
- `ntfs` – NTFS (Windows file system)
- `xfs` – High-performance file system
- `btrfs` – Modern copy-on-write file system

---

### 4. Testing and Repairing File Systems

#### 4.1 Using fsck

The `fsck` (file system check) command checks and repairs file system corruption.

**Important:** Always unmount the file system before running fsck!

**Basic usage:**
```bash
# Unmount first
sudo umount /dev/sdd1

# Check the file system
sudo fsck /dev/sdd1
```

**Example output:**
```
fsck from util-linux 2.37.2
e2fsck 1.46.5 (30-Dec-2021)
EXT4_Disk: clean, 11/7331840 files, 606693/29296640 blocks
```

**Common fsck options:**
```bash
# Automatically repair errors
sudo fsck -y /dev/sdd1

# Check without making changes
sudo fsck -n /dev/sdd1

# Verbose output
sudo fsck -v /dev/sdd1

# Force check even if filesystem looks clean
sudo fsck -f /dev/sdd1
```

**Boot-time file system checking:**

The last field in `/etc/fstab` controls fsck order:
- `1` – Check first (usually root filesystem)
- `2` – Check after root
- `0` – Don't check automatically

---

### 5. Moving Data Directly with dd

The `dd` command copies data block-by-block, bypassing the file system.

⚠️ **WARNING:** `dd` is extremely powerful and dangerous. Double-check all parameters! It's nicknamed "disk destroyer" for good reason.

**Basic syntax:**
```bash
dd if=input_file of=output_file [bs=block_size] [count=blocks]
```

#### 5.1 Cloning Drives

**Clone entire drive:**
```bash
# Copy /dev/sdb to /dev/sdc
sudo dd if=/dev/sdb of=/dev/sdc bs=4M status=progress
```

**Create drive image:**
```bash
# Backup drive to image file
sudo dd if=/dev/sdb of=~/backup.img bs=4M status=progress

# Restore from image
sudo dd if=~/backup.img of=/dev/sdb bs=4M status=progress
```

#### 5.2 Creating Bootable USB

```bash
# Write ISO to USB drive
sudo dd if=ubuntu.iso of=/dev/sdc bs=4M status=progress
sudo sync  # Ensure all data is written
```

#### 5.3 Wiping Drives

```bash
# Overwrite with zeros
sudo dd if=/dev/zero of=/dev/sdc bs=4M status=progress

# Overwrite with random data (more secure)
sudo dd if=/dev/urandom of=/dev/sdc bs=4M status=progress
```

**Useful dd options:**
- `bs=SIZE` – Block size (e.g., `bs=4M`)
- `count=N` – Copy only N blocks
- `status=progress` – Show progress
- `conv=sync` – Pad blocks with zeros
- `conv=noerror` – Continue on read errors

---

### 6. Working with ISO Images

#### 6.1 Creating ISO Images

**From CD/DVD:**
```bash
# Create ISO from physical disc
dd if=/dev/cdrom of=ubuntu.iso
```

**From directory:**
```bash
# Create directory with files
mkdir ~/cd-rom-files
cp -r /path/to/files/* ~/cd-rom-files/

# Create ISO image
genisoimage -o cd-rom.iso -R -J ~/cd-rom-files
```

**genisoimage options:**
- `-o` – Output file
- `-R` – Rock Ridge extensions (long filenames, POSIX permissions)
- `-J` – Joliet extensions (Windows long filenames)
- `-v` – Verbose output
- `-V` – Volume label

#### 6.2 Mounting ISO Images

Mount an ISO without burning to disc:

```bash
# Create mount point
sudo mkdir /mnt/iso_image

# Mount the ISO
sudo mount -t iso9660 -o loop ubuntu.iso /mnt/iso_image

# Access contents
ls /mnt/iso_image

# Unmount when done
sudo umount /mnt/iso_image
```

#### 6.3 Burning ISO Images

**Blank CD-RW media:**
```bash
wodim dev=/dev/cdrw blank=fast
```

**Write ISO to CD/DVD:**
```bash
# Basic write
wodim dev=/dev/cdrw ubuntu.iso

# With verbose output and disc-at-once mode
wodim -v -dao dev=/dev/cdrw ubuntu.iso
```

**Common wodim options:**
- `-v` – Verbose output
- `-dao` – Disc-at-once mode (for commercial reproduction)
- `blank=fast` – Quick erase for CD-RW
- `blank=all` – Full erase for CD-RW
- `speed=N` – Write speed

---

### 7. Verifying Data Integrity

#### 7.1 Using sha256sum

SHA256 checksums verify file integrity and detect corruption or tampering.

**Generate checksum:**
```bash
sha256sum filename.iso
# Output: long_hex_string  filename.iso
```

**Example:**
```bash
sha256sum ubuntu.iso
# a1b2c3d4...  ubuntu.iso
```

**Verify against known checksum:**
```bash
# Method 1: Manual comparison
sha256sum ubuntu.iso
# Compare output with published checksum

# Method 2: Using checksum file
sha256sum -c checksums.txt

# Ignore missing files in checksum file
sha256sum -c --ignore-missing checksums.txt
```

**Example checksum file (checksums.txt):**
```
7a04b54830004e945c1eda6ed6ec8c57ff4b249de4b331bd021a849694f29b8f *ubuntu.iso
78a2438346cfe69a1779b0ac3fc05499f8dc7202959d597dd724a07475bc6930 *debian.iso
```

**Verify with output:**
```bash
sha256sum -c --ignore-missing checksums.txt
# ubuntu.iso: OK
```

**Options:**
- `-b` – Binary mode
- `-c` – Check checksums from file
- `--ignore-missing` – Don't fail on missing files
- `--quiet` – Only show failures
- `--strict` – Exit non-zero on improperly formatted checksum lines

#### 7.2 Other Checksum Tools

**MD5 (legacy, less secure):**
```bash
md5sum filename.iso
md5sum -c checksums.md5
```

**SHA1 (legacy, less secure):**
```bash
sha1sum filename.iso
```

**SHA512 (more secure than SHA256):**
```bash
sha512sum filename.iso
```

---

## EXERCISES (90-minute lab)

### Pre-Lab Setup and Safety 

⚠️ **CRITICAL SAFETY INSTRUCTIONS:**

1. **DO NOT use system drives** – Only use removable USB drives or external drives
2. **Verify device names** – Always double-check with `lsblk` before any operation
3. **Back up important data** – These exercises WILL ERASE data
4. **Use test drives only** – Designate specific drives for lab exercises

**Recommended equipment:**
- One USB flash drive (4GB+ for basic exercises)
- One external USB hard drive (optional, for advanced exercises)
- Blank CD-RW disc (optional, if you have a CD/DVD burner)

**Safety verification commands:**
```bash
# List all block devices
lsblk

# Identify system drives (typically /dev/sda or /dev/nvme0n1)
# NEVER use these in exercises!

# Identify removable drives (look for "1" in RM column)
lsblk | grep "1"
```

---

### Exercise 1: Exploring Mounted File Systems 

**Objective:** Understand how to view and interpret mounted file systems.

**Tasks:**

1. View all mounted file systems:
   ```bash
   mount | less
   ```

2. Filter for only disk devices:
   ```bash
   mount | grep /dev/sd
   ```

3. View the file system table:
   ```bash
   cat /etc/fstab
   ```

4. Display disk usage of mounted systems:
   ```bash
   df -h
   ```

5. Use lsblk to see the device tree:
   ```bash
   lsblk
   lsblk -f  # with file system info
   ```

6. Find your root file system:
   ```bash
   df -h | grep "/$"
   ```

**Questions to answer:**
- What file system type is your root partition?
- What is the UUID of your root partition? (use `lsblk -f`)
- How much space is free on your home directory partition?
- How many partitions does your primary hard disk have?
- What mount options are used for your root filesystem?

---

### Exercise 2: Manual Mounting and Unmounting 

**Objective:** Practice manually mounting and unmounting a USB drive.

**Prerequisites:** Insert a USB flash drive (all data will be preserved in this exercise)

**Tasks:**

1. Identify your USB drive:
   ```bash
   # Note devices before insertion
   lsblk
   
   # Insert USB drive
   
   # Note new device
   lsblk
   ```

2. Find where it was automatically mounted:
   ```bash
   mount | grep /dev/sdX  # Replace X with your device letter
   ```

3. Unmount the drive:
   ```bash
   sudo umount /dev/sdX1  # Replace with your partition
   ```

4. Verify it's unmounted:
   ```bash
   mount | grep /dev/sdX
   df -h | grep /dev/sdX
   ```

5. Create a custom mount point:
   ```bash
   sudo mkdir /mnt/myusb
   ```

6. Mount the drive to your custom location:
   ```bash
   sudo mount /dev/sdX1 /mnt/myusb
   ```

7. Verify the mount:
   ```bash
   mount | grep myusb
   ls /mnt/myusb
   ```

8. Create a test file:
   ```bash
   sudo touch /mnt/myusb/test_file.txt
   ls /mnt/myusb
   ```

9. Unmount the drive:
   ```bash
   sudo umount /mnt/myusb
   ```

10. Try to access the mount point:
    ```bash
    ls /mnt/myusb  # Should be empty
    ```

**Questions to answer:**
- What was the original automatic mount point?
- What file system type is on your USB drive?
- What happened to the test file after unmounting?
- Can you still see the mount point directory after unmounting?

---

### Exercise 3: Device Detection and Monitoring 

**Objective:** Learn to detect and monitor device connections in real-time.

**Tasks:**

1. Start monitoring system journal:
   ```bash
   sudo journalctl -f
   ```

2. In a separate terminal, remove and reinsert your USB drive

3. Watch for kernel messages indicating device detection

4. Stop monitoring with Ctrl-C

5. Use lsblk to track device changes:
   ```bash
   # View initial state
   lsblk > before.txt
   
   # Remove USB drive
   # Wait 5 seconds
   
   # View new state
   lsblk > after.txt
   
   # Compare
   diff before.txt after.txt
   ```

6. View device information:
   ```bash
   # Detailed device info
   sudo fdisk -l /dev/sdX
   
   # File system info
   sudo blkid /dev/sdX1
   
   # Partition table info
   sudo parted /dev/sdX print
   ```

**Questions to answer:**
- What device name was assigned to your USB drive?
- How large is your USB drive?
- What is the UUID of the partition?
- What messages appeared in journalctl when you inserted the drive?

---

### Exercise 4: Working with File System Images 

**Objective:** Create and mount ISO images without optical media.

**Tasks:**

1. Create a directory with test files:
   ```bash
   mkdir ~/test-iso-files
   cd ~/test-iso-files
   echo "This is file 1" > file1.txt
   echo "This is file 2" > file2.txt
   mkdir subdir
   echo "This is file 3" > subdir/file3.txt
   ```

2. Create an ISO image:
   ```bash
   genisoimage -o ~/test.iso -R -J ~/test-iso-files
   ```

3. View the ISO file information:
   ```bash
   ls -lh ~/test.iso
   file ~/test.iso
   ```

4. Create a mount point:
   ```bash
   sudo mkdir /mnt/test-iso
   ```

5. Mount the ISO image:
   ```bash
   sudo mount -t iso9660 -o loop ~/test.iso /mnt/test-iso
   ```

6. Explore the mounted image:
   ```bash
   ls -R /mnt/test-iso
   cat /mnt/test-iso/file1.txt
   cat /mnt/test-iso/subdir/file3.txt
   ```

7. Try to modify a file (should fail - read-only):
   ```bash
   echo "new data" > /mnt/test-iso/file1.txt
   ```

8. Unmount the image:
   ```bash
   sudo umount /mnt/test-iso
   ```

9. Verify unmount:
   ```bash
   ls /mnt/test-iso
   ```

**Questions to answer:**
- What is the size of your ISO file?
- Why can't you modify files in the mounted ISO?
- What options did `-R` and `-J` provide to genisoimage?
- What does the `-o loop` option do in the mount command?

---

### Exercise 5: Checksums and Data Verification 

**Objective:** Learn to verify file integrity using checksums.

**Tasks:**

1. Create a test file:
   ```bash
   echo "Important data" > ~/important.txt
   ```

2. Generate a checksum:
   ```bash
   sha256sum ~/important.txt
   sha256sum ~/important.txt > ~/important.txt.sha256
   ```

3. View the checksum file:
   ```bash
   cat ~/important.txt.sha256
   ```

4. Verify the file hasn't changed:
   ```bash
   sha256sum -c ~/important.txt.sha256
   ```

5. Modify the file:
   ```bash
   echo "Modified data" >> ~/important.txt
   ```

6. Try to verify again:
   ```bash
   sha256sum -c ~/important.txt.sha256
   ```

7. Create checksums for multiple files:
   ```bash
   cd ~/test-iso-files
   sha256sum *.txt > checksums.txt
   cat checksums.txt
   ```

8. Verify all files:
   ```bash
   sha256sum -c checksums.txt
   ```

9. Compare different checksum algorithms:
   ```bash
   md5sum ~/important.txt
   sha1sum ~/important.txt
   sha256sum ~/important.txt
   sha512sum ~/important.txt
   ```

**Questions to answer:**
- What happened when you verified the modified file?
- How long is a SHA256 checksum (in characters)?
- Which checksum algorithm produces the longest output?
- Why would you use sha256sum instead of md5sum?

---

### Exercise 6: Safe File System Operations 

**Objective:** Practice creating and checking file systems safely.

**Prerequisites:** USB flash drive (will be erased!)

⚠️ **WARNING:** This exercise will ERASE all data on your USB drive!

**Tasks:**

1. Identify your USB drive:
   ```bash
   lsblk
   # Verify you have the correct device!
   ```

2. Unmount all partitions:
   ```bash
   sudo umount /dev/sdX*  # Replace X with your device
   ```

3. View current partition table:
   ```bash
   sudo parted /dev/sdX print
   ```

4. Check current file system (before reformatting):
   ```bash
   sudo fsck /dev/sdX1
   ```

5. Create a new ext4 file system:
   ```bash
   sudo mkfs -t ext4 -L MyUSBDrive /dev/sdX1
   ```

6. View the results:
   ```bash
   lsblk -f
   sudo blkid /dev/sdX1
   ```

7. Mount the new file system:
   ```bash
   sudo mkdir -p /mnt/newusb
   sudo mount /dev/sdX1 /mnt/newusb
   ```

8. Check available space:
   ```bash
   df -h /mnt/newusb
   ```

9. Create test files:
   ```bash
   sudo touch /mnt/newusb/test{1..5}.txt
   ls -l /mnt/newusb
   ```

10. Unmount and check the file system:
    ```bash
    sudo umount /mnt/newusb
    sudo fsck -f /dev/sdX1
    ```

**Questions to answer:**
- What UUID was assigned to your new file system?
- How much total space is available on the formatted partition?
- How much space do the 5 test files use?
- Did fsck find any errors?

---

### Exercise 7: Using dd for Backup and Recovery 

**Objective:** Practice using dd for creating drive images.

⚠️ **CAUTION:** Be extremely careful with dd commands!

**Tasks:**

1. Create a small test file:
   ```bash
   dd if=/dev/zero of=~/testfile.dat bs=1M count=10
   ls -lh ~/testfile.dat
   ```

2. View the file contents (should be all zeros):
   ```bash
   hexdump -C ~/testfile.dat | head
   ```

3. Create a file with random data:
   ```bash
   dd if=/dev/urandom of=~/random.dat bs=1M count=5
   ```

4. Compare sizes:
   ```bash
   ls -lh ~/testfile.dat ~/random.dat
   ```

5. Backup a small partition to an image (READ-ONLY):
   ```bash
   # SAFE READ OPERATION - won't modify anything
   sudo dd if=/dev/sdX1 of=~/usb-backup.img bs=4M count=10 status=progress
   ```

6. View the image information:
   ```bash
   ls -lh ~/usb-backup.img
   file ~/usb-backup.img
   ```

7. Calculate checksum of original partition:
   ```bash
   sudo sha256sum /dev/sdX1 > ~/partition-checksum.txt
   ```

8. Clean up:
   ```bash
   rm ~/testfile.dat ~/random.dat ~/usb-backup.img
   ```

**Questions to answer:**
- How long did it take to create the 10MB test file?
- What is the difference between `/dev/zero` and `/dev/urandom`?
- Why is dd considered dangerous?
- What does `bs=4M` mean in the dd command?
- What would happen if you swapped `if` and `of` parameters?

---

### Exercise 8: Advanced Storage Operations 

**Objective:** Explore advanced storage information and tools.

**Tasks:**

1. View detailed disk information:
   ```bash
   sudo fdisk -l
   ```

2. Show all block device attributes:
   ```bash
   lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,UUID,MODEL
   ```

3. Display SMART data (if available):
   ```bash
   sudo smartctl -a /dev/sda
   ```

4. View I/O statistics:
   ```bash
   iostat -x 1 5
   ```

5. Check mount options and capabilities:
   ```bash
   findmnt
   findmnt -t ext4
   ```

6. View file system disk space with inodes:
   ```bash
   df -ih
   ```

**Questions to answer:**
- How many inodes are available on your root partition?
- What model number is your primary hard drive?
- What mount options are in effect for your /home directory?

---

## CHALLENGE SECTION

### Challenge 1: Storage Concepts and Theory (20 questions)

Answer the following questions based on Chapter 15:

1. **What is the primary difference between how Linux and Windows handle multiple storage devices?**

2. **What are the six fields in an /etc/fstab entry, and what does each represent?**

3. **Why might a system use UUIDs instead of device names like /dev/sda1 in /etc/fstab?**

4. **What is a mount point?**

5. **What command shows all currently mounted file systems?**

6. **What is the difference between /dev/sda and /dev/sda1?**

7. **Why must you unmount a file system before running fsck on it?**

8. **What does the dd command do, and why is it nicknamed "disk destroyer"?**

9. **What are the two steps involved in writing a recordable CD-ROM?**

10. **What is the purpose of the -R and -J options in genisoimage?**

11. **How does mounting an ISO image with "-o loop" work?**

12. **What is a checksum and why is it important?**

13. **What is the difference between /dev/sr* and /dev/sd* devices?**

14. **Why would you use parted instead of a graphical partitioning tool?**

15. **What does "blank=fast" do when used with wodim?**

16. **What is the purpose of the lost+found directory?**

17. **What is the difference between a primary and extended partition?**

18. **What does the last number in /etc/fstab entries control?**

19. **What file systems does Linux support natively?**

20. **Why should removable media be unmounted before physical removal?**

---

### Challenge 2: Command Identification (15 questions)

Provide the correct command for each task:

1. **Mount /dev/sdc1 to /mnt/usb as read-only**

2. **List all block devices in a tree format**

3. **Create an ext4 file system on /dev/sdb1 with label "BACKUP"**

4. **Check and repair file system on /dev/sdc1**

5. **Copy entire disk /dev/sdb to /dev/sdc with progress**

6. **Create an ISO image from /dev/cdrom named backup.iso**

7. **Mount ISO file ubuntu.iso at /mnt/iso**

8. **Generate SHA256 checksum for file.iso**

9. **Verify checksums listed in checksums.txt file**

10. **Create a 100MB file filled with zeros**

11. **View partition table of /dev/sdd using parted**

12. **Blank a CD-RW disc at /dev/cdrw quickly**

13. **Write image.iso to optical disc at /dev/cdrw with verbose output**

14. **Show UUID of all file systems**

15. **Monitor system journal in real-time for device events**

---

### Challenge 3: Practical Scenarios (8 scenarios)

Provide the complete series of commands needed for each scenario:

**Scenario 1:** You need to check if your USB drive at /dev/sdc1 has any errors. Provide all necessary commands including unmounting, checking, and remounting.

**Scenario 2:** You want to create an exact backup image of your 8GB USB drive at /dev/sdc before reformatting it. Show how to create the backup and verify it was created successfully.

**Scenario 3:** You downloaded ubuntu-22.04-desktop-amd64.iso and a file named SHA256SUMS. Show how to verify the ISO file is authentic and uncorrupted.

**Scenario 4:** You have a directory ~/photos that you want to burn to a CD-ROM. Show all steps from creating the ISO image to burning it to disc (assuming /dev/cdrw).

**Scenario 5:** Your external hard drive at /dev/sdd has one large partition. You want to split it into two equal partitions. Show the complete parted commands.

**Scenario 6:** You need to mount a Windows NTFS partition at /dev/sdb1 to /mnt/windows with read-write access. Show all commands including creating the mount point.

**Scenario 7:** You want to securely wipe a USB drive at /dev/sdc by overwriting it with random data. Show the complete dd command with safety checks.

**Scenario 8:** You received a disk image file named server-backup.img. Show how to determine what file system it contains and how to mount it without writing to a physical disk.

---

### Challenge 4: Troubleshooting Exercises

**For each problem, diagnose the issue and provide the solution:**

**Problem 1:**
```
User: "I tried to unmount my USB drive but got this error:"
Error: umount: /mnt/usb: target is busy.
```
**Your diagnosis and solution:**

---

**Problem 2:**
```
User: "I ran 'sudo mkfs -t ext4 /dev/sdb' and now I've lost all my partitions!"
```
**What went wrong and how to avoid this in the future:**

---

**Problem 3:**
```
User: "The system boots to an fsck error and won't continue. It says /dev/sda2 
has errors and asks me to run fsck manually."
```
**Your step-by-step recovery procedure:**

---

**Problem 4:**
```
User: "I mounted an ISO file but I can't copy files into it."
```
**Explanation and alternative solution:**

---

**Problem 5:**
```
User: "I used dd to copy my drive but the destination drive is larger than the 
source. Now I have unused space at the end."
```
**How to reclaim the unused space:**

---

### Challenge 5: Device Name Mystery

You have the following lsblk output:

```
NAME        SIZE  TYPE  MOUNTPOINT
sda       111.8G  disk
├─sda1      976M  part  /boot/efi
├─sda2      100G  part  /
└─sda3       10G  part  [SWAP]
sdb       931.5G  disk
├─sdb1      500G  part  /home
└─sdb2      431G  part  /data
sdc         3.8G  disk
└─sdc1      3.8G  part
nvme0n1   465.8G  disk
├─nvme0n1p1   1G  part
└─nvme0n1p2 464G  part
```

**Answer these questions:**

1. How many physical drives are in this system?
2. Which drive is the NVMe SSD?
3. Which partition is the root file system?
4. Which drive is likely a USB flash drive?
5. How much space is allocated to swap?
6. Which partition on sdb is larger?
7. Is sdc1 currently mounted?
8. What type of drive is sda likely to be based on its size?
9. How would you mount sdc1 to /mnt/usb?
10. Which devices are partitioned using GPT vs MBR? (Hint: check numbering scheme)

---

### Challenge 6: Partition Planning Exercise

You have a new 1TB external hard drive. Plan a partition layout for the following requirements:

**Requirements:**
- 300GB for Linux file storage (ext4)
- 400GB for Windows-compatible storage (NTFS)
- 250GB for shared FAT32 storage
- Remaining space unallocated

**Provide:**
1. Complete parted commands to create the layout
2. mkfs commands to format each partition
3. Suggested mount points for each partition
4. Entries that would go in /etc/fstab (if permanent)

---

### Challenge 7: Advanced dd Operations

**Answer these questions about dd usage:**

1. **What is the difference between these two commands?**
   ```
   dd if=/dev/sda of=/dev/sdb
   dd if=/dev/sda of=/dev/sdb bs=4M
   ```

2. **Write a dd command that:**
   - Copies only the first 100MB of /dev/sdc
   - Uses 1MB blocks
   - Shows progress
   - Saves to a file named first100mb.img

3. **What does this command do?**
   ```
   dd if=/dev/zero of=/dev/sda bs=512 count=1
   ```

4. **How would you clone only the partition table (not the data) from /dev/sda to /dev/sdb?**

5. **Write a command to create a 1GB file full of random data for testing purposes.**

---

### Challenge 8: File System Forensics

Given this df -h output:

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda2        99G   45G   49G  48% /
/dev/sda1       974M  6.1M  968M   1% /boot/efi
/dev/sdb1       458G  380G   55G  88% /home
tmpfs           7.8G     0  7.8G   0% /dev/shm
/dev/sdc1       3.7G  8.0K  3.7G   1% /media/user/USBDRIVE
```

**Answer:**

1. Which partition is running low on space?
2. What type of file system is on /dev/shm?
3. How much space is used on the USB drive?
4. What is the total size of the root partition?
5. If you delete 10GB of files from /home, what will the Use% become?
6. Which partition is an EFI system partition?
7. Is the USB drive currently being actively used?
8. What command would show inode usage instead of block usage?

---

### Challenge 9: ISO Creation and Burning Workflow

Create a complete workflow document for:

**Task:** Creating a bootable Linux installation disc from scratch

**Your workflow should include:**
1. Commands to download an ISO (use curl or wget)
2. Commands to verify the download with checksums
3. Commands to test the ISO by mounting it
4. Commands to prepare and burn to optical media
5. Commands to verify the burned disc
6. Safety checks at each step

---

### Challenge 10: Real-World Application

**Scenario:** You're a system administrator. A user accidentally deleted important files from their USB drive. The drive hasn't been written to since the deletion.

**Tasks:**

1. What immediate action should you take?
2. What commands would you use to create a forensic image of the drive?
3. How would you safely work with the image without modifying the original?
4. What tools might help recover the deleted files?
5. Write out the complete command sequence you would use.

---

## Additional Resources

**Man Pages:**
- `man mount`
- `man umount`
- `man parted`
- `man mkfs`
- `man fsck`
- `man dd`
- `man genisoimage`
- `man sha256sum`
- `man lsblk`
- `man blkid`

**Online Resources:**
- Arch Wiki Partitioning Guide: https://wiki.archlinux.org/title/Partitioning
- GNU Parted Manual: https://www.gnu.org/software/parted/manual/
- Filesystem Hierarchy Standard: https://www.pathname.com/fhs/

**Important Safety Reminders:**
1. Always verify device names before operating on drives
2. Back up important data before any disk operations
3. Use `lsblk` to confirm device identity
4. Never run destructive commands on system drives
5. Test commands with non-critical data first

---

**End of Lab Guide**
