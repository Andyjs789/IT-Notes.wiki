# Operating System  
The whole package that manages our computer's resources and lets us interact with it.  
- Two main parts:  
  - **Kernel Space**  
    - Process Manager  
    - Memory Manager  
    - File Manager  
    - I/O Manager  
The main core, communicates directly with hardware and manages system resources  
  - **User Space**  
    - Everything outside of Kernel, things we can interact with.  
      - System programs  
      - User Interfaces  
- Most common OS  
  - Windows  
  - Mac  
  - Linux  
    - Open source operating system that is free to share, modify, and distribute.  
    - Linux itself is a kernel developed by Linus Torvalds. 
    - Linux OSs distributions:  
      - Ubuntu, debian, and red hat  
- **Kernel**  
  - File storage and file management.  
    - Just like an office, everything is sorted and organized.  
  - Process Management capabilities 
    - There a lot of programs that we run on our system.
      - To run them we manage the order they run in, how many resources it takes, and how long they run and etc...  
  - Process Scheduler   
    - Makes multitasking possible.  
      - Switches the execution of each different process on the CPU and gives the illusion things are happening simultaneously.  
  - Memory management  
    - Optimizes memory usage and makes sure our applications have enough memory to run.  
  - IO Management  
    - How our kernel talks to external devices like disks and keyboards, etc...  
      - More examples are, mics, video chats, and mouse. 
 
- ## Files and File Systems    
  - **File Handlers**  
    - File Data  
      - Data storage  
        - We write data in our hard drives in the form of *data blocks*  
        - Block storage  
          - The data can also be broken down into pieces that are written in different parts of the disk. It improves faster handling of data, because the data isn't stored on one long piece. It's also better for utilizing storage space.  
    - **Metadata**  
Tells us everything we need to know about the file  
      - when it was created, who created it, when was the last modified, who has access, etc...  
    - **File System**  
      - Windows  
        - NTFS  
          - Features of: encryption, faster access speeds, security, and more.  
      - Linux  
        - EXT 4  
          - Compatible with older EXT file systems.  

## Process Management  
A process is a program that's executing.  
A program is an application that we can run.  
  - **Kernel  
    - Manages our resources efficiently so that all the programs we want can be run  
    - Creates process, efficiently schedules them, and manages how processes are terminated. 
    - Has to schedule time for the CPU to execute the instructions in the process  
      - How does a single CPU execute multiple processes at once?  
        - *Time Slice*  
          - A very short interval of time (milliseconds) that gets allocated to a process for CPU execution.  
      - *Process*  
        - What a program wants to run, a process needs to be created for it.  
        - Needs to have hardware resources like RAM and CPU  

## Memory Management and Virtual Memory  
When a process runs, it needs CPU time and memory. Compared to hard disk drives, memory comes in smaller quantities.  
  - **Virtual memory**  
    - The combination of hard drive space and RAM that acts like memory that our processes can use.  
      - Pages  
        - When we execute a process, we take the data of the program in chunks called *pages*  
        - We store these pages in virtual memory  
          - We have to send the pages to physical memory or RAM to read them.  
          - > Have you ever worked in a word processor and then gone to a menu don't normally use and noticed the application slow down a little? It's because your computer had to load the page for that menu from virtual memory into RAM. We don't use all the features of our application at once. So why load it up at once? It's similar to cooking a recipe from a cookbook. You don't need to read the whole book just to make one recipe. You only need to read the pages of the recipe you're currently using.  
    - Swap Space  
      - Storing our virtual memory on our hard drive  
      - Disk Partitioning  

## Userspace  
How humans interact with the operating system  
  - Shell   
A program that interprets text commands and sends them to the OS to execute.  
    - Command Line Interface (CLI shell)  
      - Text Commands  
        - Used in Linux because most of the Linux machines you interact with in IT support will be accessed remotely.  
  - Graphical User Interface (GUI)  
    - A visual way to interact with the computer.
      - How we can use our mouse to click, drag, and open folders.  

## Boot Process  
To start from nothing and follow a series of steps to arrive at a fully operational system.  
  - **Rundown of the boot process**  
    - Computer is powered on  
    - The BIOS/UEFI runs a process called the power-on self-test, or post.  
      - BIOS/UEFI is a low-level software that initializes our computers' hardware to make sure everything is good to go.  
      - The post performs a series of diagnostic test to make sure that the computer is in proper working order.  
    - Devices that are attached to our system is next  
      - Hard drives, USB drives, CD drives, etc...  
    - Bootloader  
      - Small program that loads the operating system.  
    - Kernel gets loaded  
      - Controls access to our computer's resources. It loads up drivers and more so that our hardware can talk to our software. 
    - Essential system process and user space are launched  
      - Logins, Desktop environment, and basically allows us to interact with our system.  
