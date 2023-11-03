Objective:
The objective of our lab this time was to gain experience using and modifying PowerShell scripts.

Completing the lab:
We completed this lab in our viewportal.champlain.edu vm. Once we were in our vm we went to the Microsoft PowerShell. The PowerShell is a Microsoft scripting language. PowerShell consists of a command-line and a scripting language. We started the PowerShell as a administrator. PowerShell uses "Cmdlets" which are named according to a verb-noun naming standard. This pattern is used to make it easier to understand what the commands do and to make it easier to search for them. This also helps with allowing the cmdlet developers to create consistent names. The first command that we used in the lab was the get-command. 

Commands Used:
Get-Command: this cmdlet "gets" all of the "commands" available on your system. An example of this would be running the get command with the filter *file* to find anything related to files. Using the Get-Command *file* will bring up a list of all functions and cmdlets that have the word "file" in them. 
Get-Filehash (filename).txt: this prints out the hash of the given file. 