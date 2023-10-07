Objective: 
Our objective in this lab is to work with storage through adding 2 hard drives, doing some RAID'ing, and then back up & restore files. 

Steps Taken: 
The first thing that we did in this lab was to take a snapshot of our VM before doing any work on it. We did this so that if we made any mistakes we could revert the VM back to the starting point rendering any mistakes made ineffective. After doing that we started on the lab, we started off with adding two drives to our VM. We did this in the VM settings before powering the VM on. The steps taken to do this are by going to the VM settings > Add > Hard Disk > SCSI > Create New > 1.18 GB as a Single File > Give the disk a name > Finish. Once we had our two new disks set up we powered on the VM, upon powering on the VM it asks will initialize the 2 new disks. Once the disks were done initializing we went to the disk management, clicked on one of the new disks, clicked on action and picked the Create New Striped Volume. From there we added both of the new disk to the striped volume, assigned it a drive letter, and labeled it. We then saved a file in the striped drive. From there we tried breaking things so we went into the cmd and turned of the second disk of the striped disk. After that we went to look for the file we saved and recorded what happened to it. Then we deleted the striped volume and made a new one, Mirrored volume, using the two disks. With this new mirrored volume we repeated the same steps we did for the striped one. After that we were supposed to download a picture and do tests with that but the VM was not working properly so the entire class ended up having to skip that part of the lab.

Lab Journal Questions:
1. What is the largest capacity single hard drive you can find for sale on the internet? What is the capacity? How much does it cost?
-The largest single capacity hard drive I can find on the internet is 22TB and it cost $575.99.
2. What is the largest capacity single SSD you can find for sale on the internet? What is the capacity? How much does it cost?
-The largest single capacity SSD that I could find on the Internet is 8TB and goes sells for $1,701.99.
3. Find and compare 2 hard drives of the same capacity from newegg that have a significant price difference. What may be the reason for this, include one specification to back up your thoughts?
-There are many things that could contribute to different pricing between same capacity hard drives. One such thing that could cause a price difference is the speed at which the hard drive can read and write data. One such example of this is two 4TB hard drives that almost exactly the same but one has 5400 RPM while the other has 7200 RPM with the second one being more expensive. 
4. Compare an SSD to a hard drive.
-



