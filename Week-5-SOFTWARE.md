## Coding, Scripting, and Programming  

- **Coding**  
Translating one language to another.  

- **Scripting**  
Coding in a scripting language. Normally used to perform a single or limited range task.  
  - **Script Languages for Windows**  
    - PowerShell (.ps1)  
      - PowerShell is built on the .NET platform and employs many of the same elements that programming languages do. PowerShell scripts are used for building, testing, and deploying solutions, in addition to automating system management.  
    - Batch scripts (.bat)  
      - Batch scripts, also called *Batch Files*. Batch files can execute simple tasks, like calling a set of programs to run when a computer boots up. This type of script could be useful in setting up employees' workspaces when they power on their computers.  
    - Visual Basic Scripts (.vbs)  
      - Older scripting language and has been replaced by PowerShell scripts.  
  - **Script language for Linux and Unix**  
    - Shell script (.sh)  
      - Used to manipulate files, including changing file security settings, creating, copying, editing, renaming, and deleting files. They can also be used to execute programs, print, navigate the operating system, and a lot more. The scripts run in command-line interpreter (CLI) shells, such as the Bourne shell, Bourne Again Shell (Bash), C shell, and Korn shell (KSH).  
  - **Scripting uses, finding the right tool for the job**  
    - Basic automation: Python is the most commonly used, with many available automation libraries.  
    - Restarting machines: For windows it will be PowerShell (.ps1); For Linux it will be shell (.sh).  
    - Mapping network drives: Used to use Batch (.bat) or Visual Basic (.vbs) but PowerShell (.ps1) is most common for windows and shell (.sh) for Linux.  
    - Installing applications: Batch (.bat) and shell (.sh) are used for software installations. 
    - Automated backups: Windows is PowerShell (.ps1) and Linux/Unix is Shell (.sh)  
    - Gather of information and data: Python (.py) is the most popular choice along with having a lot of libraries to assist with the task. 
    - Initiating updates: Powershell (.ps1) and shell (.sh)  
  - **Security risks of using scripts**  
When using prewritten scripts or downloaded scripts from the internet, there's always risks that need to be known.  
    - Unintentionally introducing malware  
      - Downloading a script to save on time or because you found the answer could contain malware. Make sure not to use unverified sourced scripts.  
      - Malware can delete files, corrupt data and software, steal confidential information, disable systems, take down networks, and more.  
    - Inadvertently changing system settings
      - Using the wrong script can cause the user to accidentally configure harmful settings. 
        - >EX: One **MINOR** typo in a shell (.sh) script that sets file permission security in Linux could make confidential files accessible to the world.  
    - Browser or system crashes due to mishandling of resources  
      - Mishandling resources can lead to program crashes in the browser or cause the entire computer to crash.  
        - >EX: Directing too much memory to the browser can overload the computer system.  

- **Programming**  
Coding in a programming language. Special languages that software devs use to write instructions for computers to execute.  
>EX: Web browsers, text editors, music players, software.  
  - **Programming languages that can be used for scripting**  
    - JavaScript (.js)  
      - The most used programming language in the world. Used for scripting in web development, mobile and web apps, games, and more. It can also be used to develop software and automate web server functions.  
    - Python (.py)  
      - Can perform advanced tasks and import modules from libraries specially designed for automation scripts.  

## Types of Software  

- **Application Software**  
Any software created to fulfill a specific need, like a text editor, web browser, or graphic editor.  
- **System Software**  
Software used to keep our core system running, like operating system and utilities. 
- **Firmware**  
Software that's permanently stored on a computer component.  
  - >EX: BIOS  

## Recipe for Computing  

- **Assembly Language**  
Allowed computer scientists to use human readable instructions, assembled into code, that the machines could understand.  
  - >EX: Take integer from register 1, take integer from register 2, add integer from register 1 and register 2 and output to register 4.  
- **Complied programming languages**  
Uses human readable instructions, then sends them through a compiler.  
  - The compiler takes the human language and converts them into machine instructions.  
- **Interpreted languages**  
They aren't compiled ahead-of-time. A file that has code written in one of these languages is usually called a script. 
  - The script is run by an interpreter, which interprets the code into CPU instructions just in time to run them.  

## Installing, Updating, and Removing Software on Windows  
 
- Git
A version control system that helps keep track of changes made to files and directories.  