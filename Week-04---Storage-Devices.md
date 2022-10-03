# Storage Devices Overview
Storage Devices hold data and information for a computer. Types of storage devices include optical storage (CDs, DVDs, etc.), flash storage (Flash Drives, SSDs), and magnetic storage (Tape, HDDs, Floppy Disks). Storage does not always have to be on location, it can also be stored in the cloud, in a data center somewhere else.
# Hard Drive Overview
Hard drives use magnetic storage. They are typically slower than flash storage, but have a larger capacity and are cheaper to produce. There are several different form factors for hard drives including, 5.25 inch, 3.5 inch, 2.5 inch, and 1.8 inch. They are one of the most often replaced/upgraded components of a computer.
# SSD Overview
Modern SSDs are storage devices that use primarily flash memory. Unlike a HDD, they have no moving parts, allowing them to be more reliable in the long run. SSDs also write data differently than an HDD. Instead of rewriting certain sectors, data is moved within the SSD. A down side to an SSD is cost, compared to HDDs they are much more expensive per GB stored. Additionally, a HDD may be more desirable in a setting where data is constantly being rewritten, such as a surveillance system. This is because each sector of an SSD has a finite number of times it can be rewritten.
# Hard Drive Interfaces Overview
A hard drive interface dictates the specifications and rules a drive operates by. There are 2 primary types of interface, IDE and SCSI. IDE is typical in home computers and SCSI is found most commonly in enterprise solutions. Both interfaces started out using primarily parallel architectures, where data would be sent over multiple paths at the same time. However, modern drives tend to use serial architecture, since it is much simpler and allows for more devices and easier configuration. The SATA connector is the most common connector for IDE interfaces using a serial architecture. 
# Hard Drive Preparation Overview
Before a drive can be used, it must be partitioned and formatted. Partitioning allows the drive to set aside areas to use for storage and assign drive letters, and formatting prepares the drive to use a certain file system such as FAT.
A cylinder is each track on every platter that lines up. 
Hard drives are split into tracks, each track has a certain number of sectors. A sector is a section of the hard drive that typically contains 512 bytes.
A cluster is a collection of sectors and the minimum amount of space assigned to one file. Each file will have at least one cluster assigned to it.
# Fault Tolerance
A drive array can be used to provide speed and/or redundancy. RAID is a type of drive array that can provide fault tolerance, providing the drives the ability to continue to function after a software or hardware failure. RAID can also allow the drives to be hot-swapped, allowing for drives to be changed out while a computer is still running.
# Questions
## Have you used cloud storage in the past? Do you prefer local or cloud storage of your data? Explain your answer.
I often use cloud storage for school work. In fact, this file is stored on my google drive, google’s cloud storage service. I personally prefer to not store personal files in the cloud for privacy and security reasons.


## Do you think adding more platters to a hard drive increases or decreases its mean time between failures (MBTF)?
Adding more platters to a hard drive is likely to decrease the MBTF because more platters means more drive arms and read/write heads are required, increasing the number of moving parts that can fail.



