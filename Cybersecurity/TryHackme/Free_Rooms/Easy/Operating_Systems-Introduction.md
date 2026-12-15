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

Q.5] Open the File Systems tab in System Monitor.  
What Type is listed for the /dev/root device ?  
--> `ext4`.  

Q.6] After opening the Home directory on the Desktop, how many user directories exist ?  
--> `3`.  

Q.7] Navigate to Alex's home directory and explore the Documents folder.  
What is the flag value contained in note.txt ?  
--> 
```text
THM{new_pc_for_free!}
```  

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

Interaction with the OS can be divided into two main parts: the graphical user interface (GUI) and the command-line interface (CLI).  
**GUI** :   
It provides a graphical representation of all the information you want to access on your computer.   
The graphical user interface, or GUI, is a form of user interface that allows users to interact with electronic devices through graphical icons and audio indicators such as primary notation, instead of text-based UIs, typed command labels or text navigation. GUIs were introduced in reaction to the perceived steep learning curve of command-line interfaces (CLIs), which require commands to be typed on a computer keyboard.   
**CLI** :   
The command-line interface, or CLI, allows users to interact with a computer by typing text-based commands. Rather than clicking icons or menus, users enter commands using a keyboard to perform tasks. CLIs are commonly used for their speed, flexibility, and control.   
The CLI is where you enter specific text-based commands to retrieve or manipulate information. Instead of clicking on icons, you tell the computer exactly what you want using words and syntax that the system understands. This gives you far more precision, control, and speed, especially for advanced tasks, but it requires familiarity with the commands. Back to the maps analogy. Using the CLI is like entering the exact GPS coordinates of your destination. It’s direct and extremely accurate, but only if you know the correct information to type.  
**TAP** :  
A network TAP (Test Access Point)is a simple device that connects directly to the cabling infrastructure. Instead of two switches or routers connecting directly to each other, the network TAP sits between the two devices and all data flows through the TAP. Using an internal splitter, the TAP creates a copy of the data for monitoring while the original data continues unimpeded through the network.  
In Microsoft terms TAP, or Temporary Access Pass, is a time-limited or limited-use passcode that can be used by users for bootstrapping new accounts, account recovery, or when other auth methods are unavailable.  
&nbsp;

**The Operating System Landscape** :  
| Operating System Type	| Primary Use Case	| Key Characteristics |
| --- | --- | --- |
| Desktop	| Personal computers, daily work, gaming, content creation | Rich graphic interface, runs many apps at once, user-focused |
| Server | Web hosting, databases, cloud services, back-end |	Headless (no GUI), maximum uptime, multi-user, remote access |
| Mobile | Smartphones and tablets | Touch-based UI, power efficient, always connected, app sandboxing |
| Embedded | Appliances, cars, IoT devices, smart TVs, routers | Tiny footprint, runs on limited hardware |
| Virtual/Cloud	| Lab machines, containers, cloud instances | Lightweight, scalable, rapid deployment |  

&nbsp;

**Real World Operating Systems** :   
1. **Desktop** : 
- **Windows** : The most widely used operating system on personal computers.  
Windows 10 (end-of-life), Windows 11.   
- **macOS** : Apple's desktop OS, known for its polished GUI and integration with other Apple devices.  
Sonoma (14), Sequoia (15), Tahoe (26).   
- **Linux** : Not a single OS but a family of open-source operating systems called distributions.  
Ubuntu, Debian, Fedora.  
&nbsp;
2. **Server** :   
- **Windows** : Used in large networks, data centers, and corporate environments.  
Server 2016, 2019, 2022, 2025.  
- **Linux** : The vast majority of web servers, trusted for its reliability and open-source nature.  
Ubuntu Server, Debian, CentOS, Red Hat.  
- **Unix** : Large enterprises, finance, telecom, government.  
IBM AIX, Oracle Solaris.  
&nbsp;
3. **Mobile** :  
- **Android** : The most widely used mobile OS, which runs on phones, tablets, and smart devices.  
Android 14 - 16, Manufacturer versions.  
- **iOS** : Apple's mobile OS running on iPhones, iPads, and other devices.  
iOS 17, 18, 26.  
&nbsp;
4. **Embedded and IoT Devices** :   
- **Embedded Linux** : Specialized OS built into devices with dedicated functions.  
OpenWrt, Ubuntu Core, Yocto Project.  
- **Real-Time OS** : Designed for apps where tasks need guaranteed response times (aircraft controls).   
FreeRTOS, VxWorks, QNX.   
&nbsp;
5. **Virtual and Cloud** :   
- **Cloud/VM** : Massive data centers that host websites, apps, and streaming services.  
Ubuntu LTS, Amazon Linux, Rocky Linux.  
- **Container-optimized** : Lightweight alternatives to VMs that package just the app and its dependencies.  
Alpine Linux, Bottlerocket AWS, Flatcar Linux.  
&nbsp;


**Why So Many Operating Systems ?**   
Different devices and environments require different capabilities from an OS. A laptop must be user-friendly and support multitasking. Servers require stability, security, and must be able to run continuously without interruption. Mobile devices need power efficiency and hardware integration to extend battery life. Embedded systems use lightweight operating systems designed for a specialized purpose.  
The companies and communities that develop these operating systems also have their own goals. Some focus on ease of use, performance, security, openness, or customization. Because each environment values different capabilities, no single OS is the perfect fit for every situation. Instead, an ecosystem of operating systems has evolved.  



---

This Room :- [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction).  
