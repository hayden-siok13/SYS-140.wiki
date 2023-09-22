Memory Overview: 
Computer systems need software to operate. This software must reside in the computer memory. There are two main types of memory, being random-access memory (RAM) and read-only memory (ROM). They differentiate in the fact that RAM can be changed, is volatile, holds actively running applications, is found on motherboards, and stores part of the running operating system. While ROM cannot be changed, is found on network adapters, and is nonvolatile. RAM is broken down into two major types, and can be compared to a human's short term memory. These types are Dynamic RAM (DRAM) and Static RAM (SRAM). DRAM is slower but also less expensive than SRAM. The 1s and 0s inside a DRAM chip need to be refreshed. The charge which represents information(the 1s and 0s) inside a DRAM chip leaks out. The information is periodically rewritten to the memory chip through the refresh process. The refreshing can occur inside while other processing occurs. This refreshing process is one of the reasons that DRAM chips are slower than SRAM chips. Most of the memory on a motherboard is DRAM with a small amount of SRAM. The SRAM is normally found inside the process, just outside the processor inside the processor housing, and sometimes on the motherboard itself. SRAM is also known as cache memory. Cache memory holds the most frequently used data so the CPU does not return to the slower DRAM chips to get data. The data or instruction that the processor needs is usually found in one of three places: cache, DRAM, or the hard drive. Cache gives the fastest access, but if the information is not in the cache  the processor looks for it in the DRAM. If its not in the DRAM then it will look in the hard drive, the hard drive is the slowest out of all of them. It takes roughly a million times longer for a computer to access information from the hard drives than it does from DRAM or cache.

Planning A Memory Installation:
-Memory Module Types: 
Synchronous DRAM(SDRAM): Performs very fast burst memory access. New memory addresses are placed on the address but before the prior memory address retrieval and execution is complete. SDRAM synchronizes its operation with the CPU clock signal to speed up memory access. Used with DIMMS. 
Double data rate (DDR): Sometimes called DDR SDRAM or DDR RAM and developed from SDRAM technology. DDR memory can send twice as much data as the older PC133 SDRAM because data is transmitted on both sides of the clock signal (rising and falling edges instead of just rising edge).
DDR2: Sometimes called DDR2 RAM. DDR2 uses 240-pin DIMMS and is not compatible with the DDR.
DDR3: An upgrade from DDR2 (8-bit prefetch buffer compared to 4 bit with DDR2). DDR3 uses 240-pin DIMMs and is not compatible with DDR2 or DDR. The technology better supports multi-core processor-based systems and more efficient power utilization. 
DDR4: Operates at a lower voltage and faster speeds than DDR3 modules. DDR4 uses 288-pin DIMMs and is not compatible with DDR, DDR2, or DDR3. Allows for storage up to 512 GB on single module. 
DDR4L: Uses a lower voltage (1.05V) than a standard DDR4 module.
Rambus DRAM(RDRAM): Developed by Rambus, Inc., and packaged in 184-pin RIMMS (which is a trademark of Rambus, Inc.). Must be installed in pairs with dual- and quad-channel motherboards. When RIMMs are used, all memory slots must be filled, even if a slot is not needed because the memory banks are tied together. Put C-RIMM (continually RIMM), which is a blank module, in any empty (unfilled) slot. 

-Memory Features: 
Parity: A method for checking data accuracy.
Non-Parity: Chips that do not use any error checking.
Error correcting code (ECC): An alternative to parity checking that uses a mathematical algorithm to verify data accuracy. ECC can detect up to 4-bit memory and correct 1 - bit memory errors. ECC is used in higher-end computers and network servers. Non-ECC memory modules are simply modules that do not support ECC.
Unbuffered Memory: The opposite of registered memory, used in low- to medium-powered computers. Unbuffered memory is faster than registered or fully buffered memory.
Buffered Memory (registered memory): Buffered memory modules have extra chips (registers) near the bottoms of the chip that delay all data transfers by one clock tick to ensure accuracy. They are used in servers and high-end computers. If you install a registered memory module into a system that allows both registered and unbuffered memory, all memory must be registered modules. These modules are sometimes advertised as fully buffered DIMMs (FBDIMM).
Serial Presence Detect (SPD): The module has an extra EEPROM that holds information about the DIMM (capacity, voltage, refresh rates, and so on.) The BIOS/UEFI reads and uses this data for best performance. Some modules have thermal sensors (sometimes listed as TS in an advertisement) used to monitor and report memory heat conditions. 
Single-Sided Memory: A memory module developed in a special way that it actually contains two memory modules in one container (two banks). If the motherboard slot has been designed to accept this type of memory module, data is still sent to the CPU 64 without requiring more memory slots. These modules normally have memory chips on both sides, but all modules with chips on both sides are not double-sided memory.
Dual-Voltage Memory: A module that can operate at a lower voltage level (thus less heat) if the motherboard supports this feature. Note that all installed modules must also support the lower voltage for the system to operate in this mode. 
Extreme Memory Profile (XMP): A type of memory module that allows the BIOS to configure voltage and timing settings in order to overclock the memory. 

Window Disk Caching: 
Virtual memory is a method of using hard drive space as if it were RAM. Virtual memory allows the operating system to run larger applications and manage multiple applications that are loaded simultaneously. The hard drive space used increases and decreases as needed making it dynamic. If the system is frequently paging and constantly swapping data from RAM to the hard drive the cache size shrinks. The swap file should always be put on the fastest hard drive, also if possible the swap file should be kept on a different hard drive from the one the operating system is on. A swap file is a block of hard rive space that applications use like RAM, it also goes by the names of page file and paging file. All the memory space is divided into 4KB blocks of memory called pages. The operating system will allocate as much RAM as possible to an application. 

Monitoring Memory Usage under Windows:
Windows has a Performance Utility in Task Manager to monitor memory usage. To get to the task manager press Ctrl+Alt+Delete from there you'll select the performance tab, this tab has graphs that visually demonstrate the CPU and memory usage. These are some of the fields shown and their descriptions of what they show:
-Total Physical Memory: The amount of RAM installed.
-Cached Physical Memory: Memory pages that could be written to disk and be made available. 
-Available Physical Memory: The amount of memory (physical and paged) for application use.
-Free Physical Memory: The amount of available physical RAM.
-Paged Kernel Memory: Memory that can be used by applications as needed that can be copied to the paging file (which frees up RAM).
-Nonpaged Kernel Memory: Memory available only to the operating system and stay in RAM. 
-Handles: The number of resources the operating system is currently dealing with. 
-Threads: The number of objects contained within currently running processes that are executing program instructions.
-Processes: A running executable program, such as Notepad or a service that is currently running.
-Up Time: How long the system has been up.
-Commit: A snapshot of virtual memory requests---note that if the commit charge exceeds the total physical memory, the system is probably paging to the hard drive too much. Add more RAM.
-In use: The amount of memory currently being used by applications, the operating system, drivers, and processes.
-Available: The amount of physical memory for applications/operating system use.
-Committed: This shown as two numbers. The first number is how much memory the operating system has identified that needs memory (and that might get removed or paged out of RAM if other, more important, processes need space.) The second number is the amount of physical and virtual memory available. 
-Cached: The memory space that includes data needs to be written to disk before being available as well as cached data that is currently not being used.  
-Paged Pool: The memory set aside for operating system functions or device drivers that could be written to disk if necessary.
-Non-Paged Pool: Memory set aside for operating system functions or device drivers that must remain in physical memory (cannot be paged out). 
-Speed: Speed of the RAM chips.
-Slots used: Number of memory slots used for memory modules and total number of slots.
-Form Factor: Type of memory module such as DIMM or small outline DIMM (SO-DIMM) used in laptops.
-Hardware Reserved: Memory reserved for device drivers or firmware that cannot be used by Windows for any other function.

Flash Memory: 
Flash memory is a type of nonvolatile, solid-state memory that holds data even when the computer power is off. Pcs will use flash memory as a replacement for the BIOS chip. Network devices, smartphones, and tablets use flash memory to store the operating system and instructions. Some tablets can use external flash media for storage. Flash memory does not have to be refreshed like DRAM, and it does not need constant power like SRAM. 

Reflection: 
This chapter provided a lot of good information about the different types of memory computers use and the different purposes that they serve for the computer. This chapter of reading also contained a lot of useful terms and definitions for memory and the things relating to it. When it came to the section about how to install and remove the different types of memory it felt a little slow but that is simply because I have built my own computer before so I am familiar with the process of installing memory and where to do so. Overall it was a helpful chapter when it came to terms and uses of memory. 




