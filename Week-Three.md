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
