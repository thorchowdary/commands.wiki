**INTERVIEW QUESTIONS:**

**Paytm:**
1. **warmup time** in the load balancer
2. chown command
   * to change owner of the file
       `chown owner_name file_name`
3. how ssh works 
   * When you pass pemfile and when you don't pass pemfile
4. python boto3 get the tag of ec2 and if tag == yes run a lambda
5. which process will start first when you start the server -----> **systemD**
6. what is a zombie process
   * we can say that a zombie process is a terminated or completed process that remains in the process table
   **to kill zombie process:**
   * using the command "**kill PID**" where PID is the process ID of the zombie's process
7. when you restart your server the files in **\tmp** will get removed so don't store them there store/install in /opt because the name itself suggests tmp stands for **temporary**
8. you go to know the **CPU utilization is high** where do you check which one is using more CPU--using the **top** command you can see the process utilizing cpu
10. what is **iNode**:
    * a data structure that keeps track of all the files and directories within a Linux or UNIX-based filesystem.
11. sticky session in load balancer and its disadvantages
    * Disadvantages:
      *   Limits your application scalability as the load balancer cannot distribute the load evenly each time it receives a request from a client.
      *   If the server goes down, then the session is lost. If the session has important user information, it can be lost.
12. what is **r** in **cp -r**
      * **r** stands for "recursive
      * It allows you to copy directories and their entire directory trees.
      * By including the "-r" option, you enable the recursive mode of the command, which means that not only the specified directory is copied but also    all of its subdirectories and their contents

load averages in the uptime command output
When you run the "uptime" command in a terminal, the output typically includes the load average of the system. The load average is a measurement of the average number of processes that are either in a running state or waiting for CPU time over a specific period of time. The output usually looks something like this:
11:25:57 up 1 day, 2:36, 3 users, load average: 0.45, 0.67, 0.92

Hyperface:
---------------
> 1. What is the use of /proc in Linux?
It contains useful information about the processes that are currently running, it is regarded as a control and information center for the kernel.

> 1. List Users on Linux:
In order to list users on Linux, you have to execute the “cat” command on the “/etc/passwd” file

> /home in linux:
In Linux, the /home folder is the default location where user home directories are stored. Each user on the system has a separate home directory within the /home folder, and it is usually named after the username. For example, if the username is "john," their home directory will be /home/john.
1. User-specific files
2. Personal documents
3. Downloads: 
4. Desktop:
etc..

> diff between git merge and rebase.?

> HTTP methods

> what are the different file systems in linux.

  tmpfs:
    ->  tmpfs is a temporary file system stored in RAM.
    -> /tmp
  NTFS (New Technology File System):
  Linux includes NTFS support to allow read and write access to NTFS-formatted drives.
etc...

> lsblock used for:
It provides an overview of the block devices present on your system, along with their mount points.
lsblk is a command-line utility used in Linux to list information about block devices. Block devices are storage devices that work with data in fixed-size blocks, and examples include hard drives, solid-state drives (SSDs), USB drives, and memory cards.
output:
`NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT`
`sda      8:0    0  100G  0 disk`
`├─sda1   8:1    0  200M  0 part /boot/efi`
`├─sda2   8:2    0 32.8G  0 part /`
`└─sda3   8:3    0 67.1G  0 part /home`
`sdb      8:16   0  500G  0 disk`
`└─sdb1   8:17   0  500G  0 part /mnt/data`
`sr0     11:0    1 1024M  0 rom`

du (disk usage): `du -h`
df (disk free): `df -h`

> Swap memory:
------------
Swap memory, also known as swap space or swap area, is a portion of the hard disk that is used by the operating system to extend the available physical RAM (Random Access Memory) when the system's memory is fully utilized. Swap memory acts as a backup memory space and helps prevent out-of-memory errors when the physical RAM is insufficient to handle all the running processes and applications.


