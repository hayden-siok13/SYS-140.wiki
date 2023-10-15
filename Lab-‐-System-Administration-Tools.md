Objective:
Our objective of this lab is to work with Windows Sysinternals tools. There are a multitude of admin tools out there, and these are the popular ones that Microsoft distributes for free. Many of these tools function similarly to each other, which is why another goal of this lab is to learn how these programs function and what ways they work. 

Tips for the lab: 
Descriptions of the tools and their different functions can be found by typing the desired code in followed by /?. This can be done for all Sysinternal tools and will be critical to completing the lab.

Downloading Sysinternals:
The first thing that we had to do was to set everything up and download Sysinternals onto the VM that we will be working on. We went to this website: https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite. Once on this website we downloaded the Sysinternals Suite onto the VM. After doing so we unzipped the files and saved them to our desired folder. In that folder we then opened the command prompt. 

Working through the lab:
Now that Sysinternals has been downloaded and the command prompt opened we started off by using the Psinfo command. This command gives the local and remote system information. After using that command we moved onto the Pslist command that shows all of the running processes that are running in Windows. After we got the list of all of the processes running we saved the process list to a txt file on the desktop. We did that by running the command pslist > %userprofile%\desktop\processes.txt. For the next part of the lab we worked with disk utility commands. These commands could be useful in situations when you have to examine the drives of hundreds or thousands of computers quickly. Through the du command and scripting you would be able to do that. After doing some work with the du command we moved on to converting hex to decimal and decimal to hex. The command to do these two kinds of conversions is hex2dec followed by the decimal or hexadecimal number that is to be converted. After doing some conversions using this command we moved on to some independent work, where we looked through the list of all the commands and picked two to tryout and use. The first tool that I used was the pspasswd command. This command allows one to change passwords. It allows for the password for the Administrator account of the machines to be changed and can be changed while the computers are running. This is useful if someone was managing a large number of computers and needed to change the admin password on them all at once. The other tool that I used was the whois command, which shows the domain and IP of the computer. This is useful when you are working on a computer and need to quickly find out what the domain and IP of the computer is. 




