# Operating Systems : Introduction

Explore the basics of operating systems and the core features that power your computer.  

&nbsp;

## Solution :-

&nbsp;

## Answers :-  

Q.1] Which OS space has unrestricted access to your computer's hardware ?  
--> `Kernel Space`.  

Q.2] Which OS responsibility manages user accounts, authentication, and permissions ?  
--> `User Management`.  

Q.3] After opening the About This Computer shortcut, you are greeted with an overview of the system's specifications.  
What version of Ubuntu Mate is your computer running ?  
--> `1.26.2`.   

Q.4] Check out the Hardware section of the System tab.  
How much memory is allocated to your machine ?   
--> `1.9 GiB`.  

&nbsp;

## Notes :-

**OS** :   
Operating System (OS) is a layer between the hardware and the applications. From the application's perspective, the OS provides an interface 
to access the different hardware components, such as CPU, RAM, and disk storage. Examples of OS are Android, FreeBSD, Linux, macOS, and Windows.   
An operating system (OS) is the core software that coordinates everything happening on a computer. 
It sits between the user, applications, and the system’s physical hardware, acting as the invisible manager that keeps the entire machine running as one unified system.   
We need an operating system because it provides this all-important job of coordination and structuring that makes modern computing possible. Without an OS, each application 
would need direct control over the CPU, memory, files, devices, and security. This would quickly cause conflicts, and the OS handles this by acting as the central organizer.   
&nbsp;

**Examples of Hardware, Applications, OS**:-  
**Hardware** (CPU, RAM, storage, connected devices)  
**Applications** (web browser, game launcher)  
**Operating System** (Windows, Linux, macOS, Android)  

**CPU** :  
A central processing unit (CPU)—also called a central processor or main processor—is the most important processor in a given computer. 
Its electronic circuitry executes instructions of a computer program, such as arithmetic, logic, controlling, and input/output (I/O) operations. 
This role contrasts with that of external components, such as main memory and I/O circuitry,[1] and specialized coprocessors such as graphics processing units (GPUs).  
**RAM** :   
Random-access memory (RAM; /ræm/) is a form of electronic computer memory that can be read and changed in any order, typically used to store working data and machine code.  
**Linux** :   
Linux is a command line operating system based on unix. There are multiple operating systems that are based on Linux.   
&nbsp;

**System Privilege Layers** :  
Inside a modern computer, different parts of the system operate at various permission levels. Some components can communicate directly with the hardware, while regular applications run in a safer, restricted environment. This separation is intentional and helps prevent conflicts and security issues.  
- **Kernel space** : The privileged, locked-down core of the OS. This is where the kernel, the part of the operating system that directly manages hardware and system resources, runs. It has unrestricted access to the CPU, memory, storage, and all hardware components.
- **User space** : Where all standard applications run. Applications in the user space are deliberately prevented from accessing hardware directly. Whenever they need to open or save a file, play a sound, or connect to Wi-Fi, they must make a system call and request that the kernel act on their behalf.    
&nbsp;

| OS Responsibility	| What the OS Does | Example |
| --- | --- | --- |
| Process Management | Creates, schedules, prioritizes, and terminates running programs. The OS decides how much CPU time each process gets, making multitasking feel seamless | Opening multiple apps, like your browser, music player, and social media, without your computer freezing |   
| Memory Management	| Allocates RAM to processes, protects the app's memory from other processes, and reclaims memory when apps are closed. When RAM runs low, the OS uses virtual memory to keep your system stable	| Opening multiple app at once, the OS allocates RAM to each one and keeps them isolated so they don’t interfere or crash each other |   
| File System Management | Organizes files into directories, handles naming, paths, permissions, metadata (name, size, type, timestamps) | Creating a new folder, saving a photo, or setting a file to "read only" |    
| User Management	| Handles multiple user accounts, authentication, and permissions to determine who can access what | Logging in with your password and keeping your files inaccessible to other user accounts |  
| Device Management	| Loads drivers and provides a universal interface (hardware abstraction layer), so apps can say “print this” or “play this sound” | Plugging in a new mouse, printer, or external hard drive and having it work immediately |     

&nbsp;

**Firewall** :  
A security tool, hardware or software that is used to filter network traffic by stopping unauthorized incoming and outgoing traffic.  

**File system** :   
The on-disk data structures and logic an OS uses to organise, name, store and retrieve files (e.g. FAT32, NTFS, ext4).  
&nbsp;

**Operating System Security** :  
It is important to understand that every OS also acts as a security foundation.  
At a basic level, your operating system handles :   
- **Authentication** : Verifies who you are through login passwords and biometrics.   
- **Permissions** : Controls exactly what each user and app is allowed to read, write, or execute.  
- **Isolation** : Keeps every process in its own protected box (kernel/user space separation).  
- **System Protection** : Safeguards critical system files and settings from unauthorized changes.  
&nbsp;



---

This Room :- [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction).  
