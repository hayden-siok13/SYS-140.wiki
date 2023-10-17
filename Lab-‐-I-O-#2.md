Objective:
Our objective in this lab is to gain experience examining I/O properties of various devices in Linux. To gain familiarity with the Linux operating system. Something to note when working in Linux is that CTRL+C will stop a program from running. 

Working through the lab:
The first thing that we did was to load up our Ubuntu Linux virtual machine, once in Linux we navigated to the Terminal. Once in the terminal we installed htop iotop by using the command sudo apt install htop iotop. This feature that we downloaded monitors a number of things and we will be using the IO monitoring feature. To do this we ran the command sudo iotop. After running the command a bunch of lines of data will pop up and the top two lines of this page can help with quickly analyzing whether a system is struggling with disk throughput and is IO bound. This would mean that the system cannot communicate fast enough to meet the demands that are being made. You can see which users are impacting the IO performance and by how much. This sort of issue and analysis are common ways in which a system administrator might troubleshoot performance on a server. After examining the iotop results we moved on to finding some general I/O statistics, which we did by using the iostat command. The iostat command in Linux is used for monitoring system input/output statistics for devices and partitions. It monitors system input/output by observing the time the devices are active in relation to their average transfer rates. To install the iostat command we had to first download the package called sysstat. We did that by using the command sudo apt install sysstat -y. After installing that package we ran the command sudo iostat. This tool outputs details that might help an administrator determine how much time the system is spent waiting or in an idle state. The time the system is waiting is time that hardware is being wasted. The next thing we did was to measure the I/O latency in disks. To do this we will use the ioping, which is a tool used to monitor I/O latency in real time. It shows disk latency in the same way as ping shows network latency. Latency is the time it takes for data to be transfered between its original source and its destination, typically measured in milliseconds. Latency is one of the factors that impacts I/O performance. We installed ioping by using the command sudo apt install ioping. We then ran ioping using the command "ioping -c 12 .", which will test the hard drive I/O performance from the current directory. The "." tells it to use the current directory. The 12 tells it 12 times using the "-c" count switch. Finally we moved on to testing RAM I/O. The I/O performance of the disk is not the only important indicator of I/O performance. RAM also has I/O limitations. To test the RAM's memory and determine the latency we first had to instal sysbench using the command sudo apt install sysbench. After installing sysbench we ran the command sysbench --test=memory --memory-block-size=1M --memory-total-size=10G run. Which we then recorded the results of the latency. 

Conclusion:
In this lab we installed system administration tools on a Linux machine, which we then used to check various I/O related information. 

Breakdown of the iostat table:
the first section contains CPU report:

%user : It shows the percentage of CPU being utilized while executing at the user level.
%nice : It shows the percentage of CPU utilization that occurred while executing at the user level with a nice priority(the nice command, or have called nice/setpriority to lower their priority below the standard one. (This means the processes started with the nice command, or called nice/setpriority to lower their priority below the standard one. nice was the name of the system call in older unixes as well, it's been replaced by setpriority now. The command name is still the same)
%system : It shows the percentage of CPU utilization that occurred while executing at the system (kernel) level.
%iowait : It shows the percentage of the time that the CPU or CPUs were idle during which the system had an outstanding disk I/O request.
%steal : It shows the percentage of time being spent in involuntary wait by the virtual CPU or CPUs while the hypervisor was servicing by another virtual processor.
%idle : It shows the percentage of time that the CPU or CPUs were idle and the system did not have an outstanding disk I/O request.

The second section of the output contains device utilization report:

Device : The device/partition name is listed in /dev directory.
tps : The number of transfers per second that were issued to the device. Higher tps means the processor is busier.
Blk_read/s : It shows the amount of data read from the device expressed in a number of blocks (kilobytes, megabytes) per second.
Blk_wrtn/s : The amount of data written to the device expressed in a number of blocks (kilobytes, megabytes) per second.
Blk_read : It shows the total number of blocks read.
Blk_wrtn : It shows the total number of blocks written.






