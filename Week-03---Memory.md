# Memory Overview
There are two primary types of memory, Random-Access Memory (RAM) and Read-Only Memory (ROM). RAM is used to hold data for currently running applications and can be changed freely. It is also volatile, meaning it loses data when power is cut. ROM is used to store data cannot be changed, and is non-volatile.
There are two major types of RAM, Dynamic (DRAM), and Static (SRAM). DRAM is less expensive, but also slower than SRAM, and is typically used to store larger amounts of data. SRAM can usually be found on the inside the processor, beside the processor, and on the motherboard. SRAM is also referred to as cache, and is used to store smaller amounts of data that the CPU needs frequent access to at speeds that DRAM could not provide. If information cannot be found in either DRAM or the cache, it is retrieved from the hard drive.
# Memory Module Types
Overtime, technology has improved and standards for DRAM have changed. Today DDR4 and DDR5 modules are typically used in new computers, with older computers sometimes using DDR3. The difference between these modules is primarily speed, with newer modules providing faster speeds. There are also other differences, including number of pins used, and the voltage the modules run at. The motherboard chipset determines what type and speed the memory in a computer can be.
Typically, memory modules will be labeled with either PCX or DDRX. The is the type of memory, and the number that comes after represents speed for DDRX and bandwidth for PCX. For example DDR4-2400 would have a clock speed of 1200 MHz.
# Memory Features
Parity is useful for catching errors, but because it can only tell if there are an odd or even number of 1s in a string, it cannot catch errors where more than 1 bit has changed. This is why ECC is valuable, as it can detect errors of up to 4 bits, and correct individual bits that are incorrect.
# Windows Disk Caching
Virtual memory is a technology that can use hard-drive space as RAM. This is useful when the size of applications running exceeds the amount of space available on the system’s RAM. A swap file, or page file, is a space on a hard drive used for virtual memory. Typically, a larger page file allows for more performance when running multiple large and memory intensive applications. 
When a Windows system runs out of space on physical memory, it will begin to pull an application in and out of virtual memory as needed. 32-bit Windows will split the virtual memory between system processes and an individual application. In modern 64-bit windows, the memory is not split evenly between the system and applications.
# Monitoring Memory Usage under Windows
To monitor memory usage in Windows, a user can open the task manager. The task manager has information about currently running processes, and how resources on the computer are being used. To view memory usage, open the performance tab and select memory. This tab lists many details about the memory in use, including total memory, available memory, cached memory, and paged memory.
# Flash Memory
Flash memory is a type of non-volatile memory that is used for many applications. It can be used to store a motherboard’s bios, as expandable storage for smartphones or computers, and in modern computers, as a replacement to hard disk drives. SSDs which are a type of flash memory, are faster than HDDs, but are also more expensive, and not as reliable. 
The “Flash” in flash drive comes from the fact that flash drives use flash memory.
# Questions
## Have you ever had issues with a program using excessive amounts of memory or disk space and slowing down your computer? If so, how did you identify and solve the problem?
I have had issues with certain software, usually improperly configured games, using too much memory. In these instances I would open the windows task manager to see which software was causing the issue, and then kill the process. After my system resources are freed up, I would look into what caused the application to use so much memory.
## Talk about your experience with using flash memory (for example, USB flash drives) in the past. Do you think making hard drives out of flash memory rather than spinning disks would be a good decision? (We'll be discussing drives like this in more detail in a couple of weeks!)
I think it depends on the application. HDDs are typically cheaper, more reliable, more resilient, and can store higher amounts of data than SSDs. And it is for this reason that they are still useful for high volume storage, and storage that is often being rewritten, such as a NVR used to store security camera footage, or a data center that houses a very large amount of data that does not need to be accessed quickly. SSDs are useful for applications that need to be accessed quickly as they offer higher speeds than a HDD, this makes them especially useful in consumer applications.




