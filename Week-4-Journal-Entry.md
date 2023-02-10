**Process Monitor Lab**-

During this lab, we opened a process explorer in our VDIs in order to understand how processes work and organize within the computer. We learned how to find the process of a program opened on the CPU and how to investigate its threads and its locations on the computer.

Threads- A basic unit to which the operating system allocates processor time. Process threads can execute any part of the process code, including parts currently being executed by another thread

TID- Thread ID

Thread Stack- a block of memory allocated at the time the thread is created. These regions of memory are where data is added or removed in a last-in-first-out

Process- an executing program


**Secondary Storage Reading**- 

Hard drives- used to store data, they can be attached both internally or externally, they can hold up to terabytes of data

SSD-  Solid State Drive- Uses DRAM or nonvolatile flash memory instead of hard drive devices.  flash memory can be low heat producing, reliable, quiet, secure, long-lasting, and fast making them more efficient than hard drives. The only down side is cost

Wear Leveling-  is a technique used to erase and write data using all of the memory blocks instead of the same memory blocks repeatedly

SSHD- a newer hybrid between SSD technology and hard drive technology.

There are two major hard drive interfaces:
 integrated drive electronics (ATA) (commonly found in home/office computers)
and Small Computer System Interface (SCSI) (Commonly found in network servers)

Parallel Architecture- This means that multiple bits are sent over multiple paths.

Serial Architecture- a point-to-point bus where each device has a single connection back to the controller. Bits are sent one at a time over a single link. 

Partitioning- Allows a drive letter to be assigned to one or more parts of the hard drive. It  divides the drive so the computer system sees the hard drive as more than one drive

Cylinders- A specific track on a platter that corresponds to the same track on every platter above and below it.

Sector- Separates tracks (circles) into smaller pieces, each sector contains 512 bytes

Cluster- the smallest amount of space reserved for one file, this is measured in a specific number of sectors.

Fault tolerance- The ability to continue functioning after a hardware or software failure this can be achieved through using RAID (Redundant array of independent disks)


**Volatility Lab **-

This was a fun lab, it was really cool to be able to use the volatility program and the computer commands to look at computers' RAM memory from 2005. It was really interesting to see all the data that we had access to especially the password hashes, it felt like a first-hand investigation.

PID- Process ID

Offset- How Volatility refers to the specific area of memory where the process is located

Dir command- This will show a list of files and folders in the current directory

Something to take away front his lab is realizing that it is important to restart computers especially if someone else has access to the computer or whoever else has access will be able to see all your password hashes and potentially use those to crack your passwords.
