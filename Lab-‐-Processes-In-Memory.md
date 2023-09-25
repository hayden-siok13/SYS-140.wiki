Before starting breakdown: 
In this lab we will be using a tool called "Volatility", which is used to view the contents of memory. Directly accessing the contents of physical memory is not a common practice. It is mainly used in forensics and some cyber labs. Through using Volatility the contents of physical memory can be saved to a file. This tool is typically used during forensic investigation or cybersecurity incidents where it is best to collect RAM as soon as possible. What we see in the memory dump would be lost if the computer was restarted, this means that it is important to keep a machine running when possible to capture memory.

Objective:
Our objective in this lab is to examine the contents or memory recovered by Volatility.

Steps taken during the lab:
This lab was done in a VM and we started off by downloading a file from the link given to us. This file contained the program volatility called vol.exe. This link also included a sample memory image file that we examined for this lab. We went though the process of downloading and installing the  program. After that we navigated to the command prompt where the bulk of this lab was done. While in the command prompt we used the command dir to look at the files in the directory. From there we used the Volatility tool to extract data from the image we downloaded with the program. We then used the command (vol.exe -f xp-laptop-2005-07-04-1430.img.imageinfo) to look at information about the image. Using this command we were able to view the date and time of the image. Then our next step was to extract a list of processes that were running when this memory dump was performed. The next command we used was (vol.exe -f xp-laptop-2005-07-04-1430.img pslist). This command was used to list the running processes. We examined these processes and looked for the Firefox one. We used this to answers questions. When you are listing processes, knowing the full path to each process is essential during an investigation to locate where malicious files may be running. Next we ran the command (vol.exe -f xp-laptop-2005-07-04-1430.img cmdline) so that we could observe the paths to each process. After that we ran the command (vol.exe -f xp-laptop-2005-07-04-1430.img hashdump) to print the hashes of passwords. That is why it is potentially important to restart your computer after each use when sharing a computer. Someone could potentially crack a password this way if they had the hash. 


Useful Commands:
dir: this command is used to show a list of files and folders in the current directory.
imageinfo: this command is used to give information on a desired image.
pslist: this command is used to list the running processes.
cmdline: this command is used to shows the paths to each process.
mkdir _____: this command is used to create a folder and name it whatever you fill in for the blank.


Tips/Tricks learned:
While in the file explorer if you go to the path bar and type CMD and hit enter it will pull up the command prompt in the given folder that you were viewing in the file explorer.