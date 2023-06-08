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
8. you go to know the **CPU utilization is high** where do you check which one is using more CPU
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





