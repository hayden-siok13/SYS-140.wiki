Intro: 
When a new drive is installed or is being reused it must be reconfigured so that it can be managed by the operating system. Creating volumes and partitions set up the logic of the storage device. The drive can be pictured as a blank piece of paper. Creating a volume is comparable to drawing a grid on that paper with the rows and columns labeled such that you can identify every block on that grid with a number. 

Objective: 
To gain experience accessing the tools used to set up, examine, and fix drive volumes and file systems. 

Part 1 - Disk Management:
The first thing we will be using in this lab is the disk management tool. This tool shows the physical disks as well as their volumes this tool is also used for examining, creating, and removing configurations on a disk. For the first part of the lab we answered some basic questions about the disks.

Part 2 - Examining volumes, partitions and disks with DISKPART:
For the second section we were working in the cmd using commands to reveal various information about the storage on a windows 10 VM. The first command we used was diskpart to launch the windows tool diskpart. The next command we used was list disk. This command listed the physical disks on a computer that aren't removable. After that we used the command list volume, which gave us a table of information about the disks and drives. The table includes information on the volume, drive letter (Ltr), drive label, file system (Fs), type, size, status, and some other information. Next we used the command select disk #. This command is used to select the disk that you want, which in our case was disk 0. Once we selected the disk we used the command detail disk to get information about disk 0. Finally we used the command select volume 1 to select the volume labeled 1 and then the command filesystems to get the information on the file systems that are on that volume. After that we exited diskpart by using the exit command.

Part 3 - Checking Disks for problems - CHKDSK
Troubleshooting problems can involve looking for issues with the file system and volumes on a drive. If the operating system were reporting errors or crashing, it would be a good idea to check the disk for errors. The command chkdsk, meaning check disk, is a built in Windows tool for checking the disks. Sometimes the command will run automatically at startup after a crash but it can also be run from a command line. 


I didn't run into any issues or problems during this lab other than not originally opening my VM cmd as an administrator which prevented me from using chkdsk at first. To open the cmd as an administrator type cmd into 2indows search bar and right click on cmd and pick the open as administrator option.

Terms:
file system: is a method and data structure that the operating system uses to control how data is stored and retrieved.

physical disk: A data storage device that can store and retrieve digital information using one or more platters coated with a thin magnetic layer. 

volume: A named logical area of the physical disk. It serves as a type of container for the file system and provides a structure for accessing data.

partition: To divide into parts or shares, in storage terms it is a logical division of a hard disk or a volume. 
