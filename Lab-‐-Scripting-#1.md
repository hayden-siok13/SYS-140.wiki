Objective:
The objective of our lab this time was to gain experience using and modifying PowerShell scripts.

Completing the lab:
We completed this lab in our viewportal.champlain.edu vm. Once we were in our vm we went to the Microsoft PowerShell. The PowerShell is a Microsoft scripting language. PowerShell consists of a command-line and a scripting language. We started the PowerShell as a administrator. PowerShell uses "Cmdlets" which are named according to a verb-noun naming standard. This pattern is used to make it easier to understand what the commands do and to make it easier to search for them. This also helps with allowing the cmdlet developers to create consistent names. The first command that we used in the lab was the get-command. We then created a file with the name (firs name).txt. After creating this file we found the has of the file using the command Get-Filehash. The next thing that we did was practiced using the test-path command. We used the command test-path C:\Users\hayden.siok\Desktop\hayden.txt. We ran this command once with the file existing and then deleted it and ran it again to see the output when the file did not exist. The next part of the lab was to make a script. A script is a set of commands that can be reused, the first script that we made was made in a txt file. In a new text file we typed the command get-date and saved it as getdate.ps1. ps1 is the extension used for PowerShell scripts. We then ran our script using the command C:\Users|hayden.siok\Desktop\getdate. When running a script you have to path it even if you are working in the directory that it is in. You can specify the current directory by using "./". When adding commands to a script they will run in the order that they are in the text file. The final thing we did in this lab was to make a new script for scraping a website. Data scraping involves extracting data into a readable format. This is a particular type of data such as all links on a web page. Scraping gets a bad name for its unethical uses in obtaining data that is not publicly available, but scraping public sites is a common way to collect links for search engines, advertising and research. The first scraping script that we made was one to scrape all links from google.com. The script looked like:
$SiteAdress = "http://google.com"
$HttpContent = Invoke-WebRequest -URI $SiteAdress
$HttpContent.Links | Foreach {$_.href }
We  then saved that as a .ps1 and ran the script in the PowerShell. We modified the script next so that we scraped apple.com. We modified the script one more time that way it was a reusable script that we could keep running The command we used to make is reusable was:
param([string]$a)
$SiteAddress = $a
$HttpContent = Invoke-WebRequest -URI $SiteAddress
$HttpContent.Links | Foreach {$_.href }
After saving this script we were able to run it using the command C:\Users|hayden.siok\Desktop\scrape "gnu.org" to scrape the website gnu.org. This script is reusable as we can continue to reuse it by simply changing the website in the quotes. 

Commands Used:
Get-Command: this cmdlet "gets" all of the "commands" available on your system. An example of this would be running the get command with the filter *file* to find anything related to files. Using the Get-Command *file* will bring up a list of all functions and cmdlets that have the word "file" in them. 
Get-Filehash (filename).txt: this prints out the hash of the given file. 
test-path (file path): this command is used to "test: whether elements of the "path" exist. The command will return TRUE if all the elements exist, and will return FALSE if any are missing. 

Reflection of the lab:
This lab was pretty easy and I didn't have any issues on the lab. I made one small errors when writing one of my commands, so I should make a habit of double checking all of my spelling on my scripts before saving them to make sure they are 100% right before saving. 