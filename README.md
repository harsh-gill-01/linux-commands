# COMPREHENSIVE GUIDE TO LINUX 

## WHAT IS LINUX? ##

**DEFINITION:**

* **Linux** is a highly secure, flexible, and **open-source operating system (OS)** originally based on the principles of Unix.

* **Open-Source**: This means the source code is completely open to the public. Anyone can freely view, modify, customize, use, and contribute to its ongoing development.

* **Operating System (OS)**: An OS acts as a core interface between the user and the computer hardware. It manages system resources, handles communication, and allows users to download, install, and run various software applications.

---

**EXAMPLES OF OPERATING SYSTEMS:**
 
* Apart from Linux, other widely used operating systems include **Microsoft Windows** and **Apple macOS**.

* *Fun Fact*: **Android** used in mobile phones is also internally powered by the **Linux kernel!**

---

**BACKGROUND & HISTORY OF LINUX:**

* **Linux** was created by a **Finnish** software engineer named **Linus Torvalds** in **1991**.

* The name "Linux" is a clever combination of the creator's name **Linus** and **Unix**.

* Linux is designed as a **Unix-like** operating system, built from scratch to mimic the behavior of Unix without using its proprietary code.

---

**WHAT IS UNIX?**

* **Unix** is a powerful, multi-user, and multitasking operating system originally developed in the **1970s** at **AT&T's Bell Labs**.

* It serves as the historical foundation and design inspiration for many modern operating systems.

* While Linux is not directly derived from Unix code, it follows the **Unix philosophy and architecture** closely. This is why Linux is universally described as being **"based on Unix"**.

---

**LINUX vs UNIX:**

* **Unix** is a proprietary (licensed) system, whereas **Linux** is completely free and open-source.

* Linux is inspired by Unix and designed to be **Unix-like**. It works on the same principles and standards, making it **work smoothly with** Unix software and commands.

* This is why Linux commands look very familiar and work exactly like Unix principles.

---

**LINUX IS NOT AN OS:** 

* We cannot use Linux directly because it is not a complete operating system on its own.

* Linux is actually just an open-source **KERNEL**.

---

**WHAT IS A KERNEL?**

* A **Kernel** is the heart or core part of an operating system.

* It acts as a bridge to manage system resources and handles all communication between the computer **hardware and software**.

---

**BRIEF EXAMPLE TO UNDERSTAND:**

* Think of the **Kernel** as a **car engine**. Every car needs an engine to run, and similarly, every operating system needs a kernel to function properly.

* So, the **Kernel is the engine** fitted inside various complete operating systems.

* In the tech industry, there are many different operating systems (called Linux Distributions or Distros) that are built using the exact same **Linux Kernel**.

---

**EXAMPLES OF LINUX DISTRIBUTIONS:**

* **Linux Ubuntu, Linux CentOS**, and **Linux RedHat** are popular examples of operating systems built using the Linux Kernel. These are universally known as **Linux Distributions** or simply **Distros**.

* These operating systems are completely powered by the core **Linux Kernel** (the main engine). So, we do not use the raw Linux kernel directly; instead, we use these complete Distros built around it.

---

**WHAT ARE LINUX DISTRIBUTIONS (DISTROS)?**

* A **Linux Distribution (Distro)** is a complete operating system created from a collection of software.

* It includes the core **Linux Kernel**, a graphical interface, various system utilities, and a **package management system** (like **`apt`**) to easily install, update, and manage software applications.

---

**KEY FEATURES OF LINUX:**

* **Open Source:** The source code is completely free and available to the public, allowing anyone to modify and customize it.

* **Multiuser:** Multiple users can access system resources and run applications simultaneously without affecting each other.

* **Multitasking:** The system can handle and execute multiple tasks or processes at the exact same time smoothly.

* **Security:** Provides strong, built-in security features, user permissions, and regular community updates to stay protected.

* **Portability:** Highly flexible and can run efficiently on various hardware platforms, from old laptops to massive cloud servers.

---

**MARKET DEMAND:**

* **Job Roles**: Linux skills are in massive demand for high-paying roles such as **System Administrators**, **DevOps Engineers**, **Cloud Architects**, **Software Developers**, **Network Engineers**, and **Cybersecurity Professionals**.

* **Industry Adoption**: Top tech giants like **Google**, **Meta (Facebook)**, and **Amazon**, as well as major financial institutions and healthcare providers, heavily rely on **Linux** to run their entire IT infrastructure.

---

**RECOMMENDATION FOR BEGINNERS:**

* **Ubuntu**: It is widely used, highly beginner-friendly, and has extensive documentation with a massive community for instant support.

* (**Note**: All the practical guides and live terminal examples in this bundle are fully tested on **Ubuntu**).

* **CentOS**: It is the popular community version of **Red Hat Enterprise Linux (RHEL)** and is commonly used in enterprise server environments.

---

**UNDERSTANDING VIRTUAL MACHINES (VMs)**

**WHAT IS A VIRTUAL MACHINE?**

* **Definition:** A Virtual Machine (VM) is a software-based computer that runs inside your actual physical computer. It acts exactly like a completely independent and separate computer system. Since it is made of software, you cannot physically touch it, but it works exactly like a real hardware computer.

* **Real-World Example:** On your laptop, **Windows or macOS** is your main physical operating system. But when you run another separate operating system inside it—like **Ubuntu Linux** that isolated secondary system is called a Virtual Machine.

* **How it Works:** It borrows a small part of your physical computer's resources—like a little bit of **RAM, CPU, and Hard Disk space** to run this separate operating system smoothly.

* **The Big Benefit:** You can install and run **Ubuntu Linux** or any other distro **(RedHat, Fedora, Mint, CentOS)** inside a VM. It is **100% safe**. Even if you run a wrong command or break something inside the Linux VM, your main Windows/macOS system will remain completely untouched and secure.


**VIRTUALIZATION EXPLAINED**

* **Understanding Cross-Platform Access:** Your physical laptop or computer is the main **hardware** resource. For example, if your system has **Microsoft Windows** installed by default, you do not need to delete it to use **Linux**. By using **virtualization technology**, Windows remains completely safe on your system while you seamlessly access and run your desired Linux environments like **Ubuntu, RedHat, or CentOS.**

* **Universal Compatibility (Not Just for Windows):** Virtualization is not restricted to **Windows** users. It is a **universal technology**. If you are using macOS, you can use virtualization to run Windows or Linux. Similarly, if your default operating system is Linux, you can easily host and access macOS or Windows environments inside it.

* **Multi-OS Management:** Virtualization allows you to securely access, set up, and run multiple operating systems simultaneously on a single piece of computer hardware.

* **The Layer Architecture:** Under the hood, virtualization acts as an intelligent software layer between your physical hardware and the multiple operating systems. It smoothly manages communication between different systems by efficiently dividing a single physical computer server into multiple independent virtual computers.

**UNDERSTANDING HYPERVISORS**

**What is it?:**

* A **Hypervisor** is a software layer that allows you to create and run Virtual Machines (VMs). It acts as a manager that helps you easily set up, create, and maintain different virtual environments on one computer.

**REAL-WORLD EXAMPLES:**

* **Popular Tools:** Free tools like **Oracle VirtualBox** and **VMware** are great examples of hypervisors. They help you run multiple operating systems at the same time by **dividing** your computer's main hardware into smaller, isolated VMs.

* **Easy Access:** You just need to install Oracle VirtualBox or VMware software on your computer, create a new VM, and you can easily access any other operating system without disturbing your main system.


**TYPES OF HYPERVISORS**

* Hypervisors are divided into two main categories depending on where they are installed and how they manage the hardware resources.

**1**. **TYPE-1 HYPERVISOR (Bare-Metal)**

* **How it works:** This hypervisor installs **directly on the computer's physical hardware.** It does not need a default operating system like Windows to run.

* **Where it is used:** Tech companies and cloud giants (like **AWS, Azure, and Google Cloud**) use Type-1 hypervisors in their massive data centers because they are incredibly fast, secure, and highly efficient.

* **Popular Examples: VMware ESXi, KVM,** and **Microsoft Hyper-V**.

**3**. **TYPE-2 HYPERVISOR (Hosted)**

* **How it works:** This hypervisor installs or hosts **on top of your existing operating system** (like a regular app on Windows or macOS) that is why it is called hosted.

* **Where it is used:** It is perfect for software developers and students for personal practice, testing new applications, and running a safe Linux sandbox on their regular laptops.

* **Popular Examples:** **Oracle VirtualBox** and **VMware Workstation**.

**NOTE:**

* The basic functionality of a **Bare-Metal Hypervisor** and a **Hosted Hypervisor** is the same. The only difference is that Bare-Metal installs directly on the physical computer hardware, while a Hosted hypervisor runs inside an existing operating system (like running Linux inside Windows).

**HOW DOES A HYPERVISOR WORK?**

* A hypervisor (like VirtualBox or VMware) dynamically borrows and shares the main hardware resources from your host operating system (the pre-installed OS on your laptop).

**AN EASY EXAMPLE:**

* Imagine you have a laptop with **8 GB RAM** and **100 GB Disk Space**. You install a hypervisor (VirtualBox) on it to run another operating system.

* The hypervisor will now divide your main hardware resources to create an isolated mini-computer inside your laptop. This mini-computer is called a **Virtual Machine (VM)**.

**RESOURCE DIVISION:**

* Suppose you create two different Virtual Machines (Linux and macOS) on your laptop. The hypervisor will divide your total resources like this:

* **VM 1 (LINUX):** Consumes **2 GB RAM** and **30 GB Disk Space** out of your total 8 GB RAM and 100 GB HDD.

* **VM 2 (macOS):** Consumes **3 GB RAM** and **30 GB Disk Space**.

* *Remaining for Main Windows:* Your main host laptop is left with **3 GB RAM** and **40 GB Disk Space** to run smoothly.

**WHY DO WE NEED TO CHOOSE AN OPERATING SYSTEM?**

* **OS Selection is Mandatory:** When you create a Virtual Machine, it acts exactly like real physical hardware. Just like a physical laptop cannot perform any work without an operating system (like Windows or macOS) installed on it, a VM also requires you to select and install an operating system (like **Ubuntu Linux**) to actually run applications and perform tasks.

**BENEFITS OF VIRTUAL MACHINES (VMs)**

* **Cost Efficiency:** You do not need to buy new physical hardware to try or use a different operating system. For example, you don't need to purchase an expensive Apple laptop just to test or use macOS features.

* **Zero Risk Sandbox:** There is absolutely no risk of causing any damage or errors to your primary operating system (your default pre-installed OS like Windows).

* **Safe Application Testing:** You can easily test any software or custom script on different operating systems in a completely isolated environment without touching your host machine.


**WHY DO COMPANIES USE VIRTUALIZATION?**

* In the corporate world and massive cloud data centers, virtualization is highly essential because it provides huge financial and operational advantages:

* **Cost Efficiency:** It is extremely cheap compared to buying multiple physical servers. Companies can run dozens of virtual environments on a single physical machine, saving massive amounts of money.

* **Resource Optimization:** It drastically reduces **physical space, energy consumption (electricity bills), and cooling costs** in data centers.

* **Reduced Workload:** Managing virtual infrastructure requires less manual effort, allowing IT teams to automate server setups and reduce overall operational workload.

* **Instant Backups via Snapshots:** Hypervisors allow administrators to take a **"Snapshot"** of a Virtual Machine. A snapshot freezes the exact active state of the system, acting as a quick backup point.

* **Easy Disaster Recovery:** If a virtual server crashes or encounters an error, companies can instantly restore it back to a healthy state using the saved snapshot within seconds.

**BONUS CONCEPT: WHAT IS A SNAPSHOT?**

* **The Save-Game Layout:** A **Snapshot** acts exactly like a "Save Game" button for your Virtual Machine. It captures and freezes the exact state, files, and memory of your Linux system at a specific moment.

* **The Ultimate Safety Net:** Before performing risky operations or editing system files (like **`.bashrc`**), you take a snapshot. If a wrong command completely crashes or breaks your Linux system, you can press **`Restore`** to bring your system back to that healthy point in just 5 seconds, avoiding a full reinstallation.


**HOW LARGE COMPANIES USE SNAPSHOTS IN REAL LIFE**

* In big IT companies and cloud data centers, engineers use snapshots every day for these simple reasons:

* **1**. **Safe Software Updates:** Before updating any software or app on a live company server, engineers always take a snapshot. If the new update crashes the website or causes an error, they instantly restore the clean snapshot. This keeps the website running without disturbing the users.

* **2**. **Fresh Testing Environments:** Testing teams need a clean computer to test apps. After testing an app (which creates a lot of junk files), they simply restore the virtual machine back to its original snapshot. This gives them a fresh, clean system for the next test instantly.

* **3**. **Cyber Security Defense:** When a company installs a new security patch to block hackers, they take a snapshot first. Also, if a test computer accidentally gets infected with a virus, engineers do not waste time cleaning it. They just reset the computer to a healthy snapshot in 5 seconds.


**MASTERING THE VIM EDITOR**

**WHAT IS VIM?**

* **Core Definition:** Vim (Vi Improved) is a highly powerful, text-based file editor used in **Linux** environments. It helps a lot whenever you need to create, view, or modify files.

* **The Upgraded Tool:** There are other editors in Linux like **Vi** and **Nano**. Nano is very beginner-friendly, while Vi is the classic editor. Vim is the upgraded version of Vi, packed with new features and advanced functions. It requires a little bit of knowledge to operate, but it turns you into a pro user.

---

**HOW TO CHECK AND INSTALL VIM?**

If you want to check whether Vim is already installed on your system or you want to install it from scratch, use the following simple terminal commands:

---

**1**. **Check if Vim is Installed:**

To verify if Vim is present on your machine, run this command:

```bash
`which vim`
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0de12243-68f0-4593-88bd-ac75c0eb6901" />

---

**2**. **Install Vim (If not present):**
 
If the previous command shows no path, you can easily install the Vim editor on your Ubuntu/Debian system by running:

```bash
sudo apt install vim
```

---

**HOW TO RUN VIM FROM THE TERMINAL?**

* To open the Vim editor directly without creating or opening a specific file, simply type the following command in your terminal and press **`Enter`**:

```bash
vim
```
---

**EXPECTED OUTPUT: THE VIM WELCOME SCREEN**

* When you execute the raw **`vim`** command, you will be greeted by the official Vim welcome and information dashboard inside your terminal screen:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/194b5f11-1c61-43be-a404-6c1694f49e7a" />

**KEY DETAILS DISPLAYED ON THE SCREEN:**

* **Version Info:** Shows the current version of the editor (e.g., **Vim version 9.1**).

* **Core Shortcut Tip:** The screen itself helps beginners by displaying the most important command to close the editor: type **`:q`** and press **`Enter`** to exit.

---

**CREATING AND EDITING A NEW FILE**

* To create a completely new file or open an existing file for editing, enter the **`vim`** command followed by your desired filename.

**SYNTAX:**

`vim <file_name>`

**EXAMPLE:**

`vim new_file`

```bash
vim new_file
```

---

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/da9588c2-54ff-4cce-9d13-d72c0bd12496" />

---

**INSIDE THE VIM EDITOR WINDOW**

* Once you press **`Enter`**, Vim will switch to the editor screen where you can perform all your text editing operations.

* **File Status Indicator:** If you created a brand new file, you will immediately see your filename followed by a **`[New]`** tag at the very bottom-left corner of the screen (e.g., **`"new_file" [New]`**). This confirms that the file is fresh and empty.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8f9534b4-c19e-41bd-8cd7-fcdce7d9183f" />

---

**HOW TO START WRITING IN VIM (INSERT MODE)**

* **The Default State:** When you open Vim, you cannot start writing or typing text directly. You are inside the **Normal Mode** by default.

* **Switching to Insert Mode:** To start editing or writing code, you must first press the small **`i`** key on your keyboard.

* **The Indicator:** Once pressed, the status line at the very bottom-left corner will display **`-- INSERT --`**, confirming you are now in the typing mode.

---

**EXPECTED OUTPUT: INSERT MODE**

* Once you press the shortcut key, the terminal will dynamically display the mode transition at the very bottom:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e9c8f46c-f723-436a-9a6b-6329116ed53c" />

**SHORTCUT ACTION:**

* **`i`** — Press this key to switch from Normal Mode to Insert Mode to start editing or writing your text.

```bash
i
```

---

**HOW TO SAVE AND EXIT VIM**

* Once you have finished writing or editing your file, you must return to the terminal by safely saving your changes. Follow these precise steps:

**1**. **Exit Insert Mode:**

• First, press the **`ESC`** key on your keyboard. This will instantly remove the **`-- INSERT --`** tag and take you back to **Normal Mode**.

**2**. Save and Close Command:

• Type a colon **(`:`)** and then type **`wq`** (which stands for **W**rite and **Q**uit), then press **`Enter`**.

**KEYBOARD SHORTCUTS:**

* **`ESC`** — Leave **`-- INSERT --`** mode and go back to Normal Mode.

* **`:wq`** — Save your changes and exit the editor.

---

**EXPECTED OUTPUT: RETURN TO NORMAL MODE**

* When you press the **`ESC`** key, the **`-- INSERT --`** indicator will instantly disappear from the bottom-left corner of your screen, as shown below. This confirms that you have successfully left the typing mode and returned to **Normal Mode**.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ef930f7e-8a5a-44d0-a461-11bb67417111" />

---

**EXPECTED OUTPUT: EXECUTING THE SAVE COMMAND**

* After returning to Normal Mode, type a colon **(`:`)** followed by **`wq`**. You will see the command appear at the very bottom-left corner of the screen, exactly as shown below. Now, press **`Enter`** to save your work and safely exit back to your main terminal window.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0c79842f-4ca2-42a8-a9d0-4f5a4f1f9c5d" />

---

**EXPECTED OUTPUT: VERIFYING THE SAVED FILE**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/53b1bd4f-29ef-4077-bb19-05bab428112f" />

* After executing the save command, you will immediately return to your main terminal screen. You can now verify that your file was successfully saved and created by using the following commands:

**1**. **Check if the file exists:**

```bash
ls
```

As shown in the output, **`new_file`** is now visibly present inside your directory.

**2**. **View the saved content inside the file:**

```bash
cat new_file
```

**EMERGENCY FIX: HOW TO QUIT WITHOUT SAVING?**

* **The Problem:** If you open a configuration file by mistake and accidentally type something incorrect or unnecessary, you do not want to save those broken changes.

* **The Solution:** You can force-close the editor immediately without saving anything by running the force-quit command.

**STEPS TO FORCE QUIT:**

**1**. Press the **`ESC`** key to leave Insert Mode and return to Normal Mode.

**2**. Type a colon **(`:`)** followed by **`q!`** (which stands for **Q**uit immediately with an exclamation mark to force the action), then press **`Enter`**.

**KEYBOARD SHORTCUT:**

`:q!`

**EXPECTED OUTPUT: FORCE QUITTING IN ACTION**

**1**. **Simulating an Accidental Edit:**

* Suppose you accidentally type a string of incorrect characters (like **`abchsodhslfn`**) inside your file. To discard this change, press **`ESC`**, type **`:q!`**, and hit **`Enter`**.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a69bc8df-63ac-4e33-ade7-2f156b70e0b1" />


**2**. **Verifying the Rollback:**

* Once you are back in the main terminal, execute the **`cat`** command to view the file contents. As shown in the output, the corrupted text was successfully discarded, and only your original healthy text remains:

```bash
cat new_file
```

<img width="400" alt="image" src="https://github.com/user-attachments/assets/1b97c4f2-a499-4cdb-8fe1-19fe9a59c273" />

---

# Linux Commands #

## My Linux Commands And Bash Scripts Notes ##

* **`ls`** - To **list all the contents** (files and folders) of our **current directory**.

```bash
ls
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/be73df06-9236-432f-9fa1-e12a1ee15256" />

---

* **`pwd`** - To **check which directory or location** we are **currently working in**.

```bash
pwd
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ff1b54b0-3440-41a6-b55b-320d0baead12" />

---

* **`clear`** - To clear **our terminal screen**. You can also use **`CTRL + L`** to **clear your terminal faster** than typing **`clear`** command.

**DIFFERENCE:**

* **`clear` command**: It **clears the terminal screen** by pushing your previous terminal work upward. If you **scroll up**, you can still see your previous commands and output logs.

* **`CTRL + L` shortcut**: This is an **instant keyboard shortcut**. It does the same job rapidly without requiring you to type anything, helping you **work much faster**.

```bash
clear
```

**EXPECTED OUTPUT (`clear` command):** 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c0f237ca-438d-4ad2-8515-e07cb842b0c6" />

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ff21990b-b45d-4f31-89c9-29f4394134ce" />

---

* **`date`** - To **check the current date**, along with the **exact time and timezone**.
  
```bash
date
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ba21578d-6138-46fb-853f-be55d65f16d5" />

---

* **`touch`** - To **create an empty file** in Linux.

**SYNTAX:**

* `touch [file_name]` 

**EXAMPLE:**

* `touch my_file`

```bash
touch my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4d1d143b-53d9-451d-92b8-2135d3469925" />

---

* **`mkdir`** - To **create a new folder** (directory) in Linux.

**SYNTAX:**

* `mkdir [folder_name]` 

**EXAMPLE:**

* `mkdir my_folder`
 
```bash
mkdir my_folder
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/6ef15c28-a0c7-41f3-a9c2-41a8b09342e0" />

---

* **`rm`** - To **delete a file** in Linux.
  
**SYNTAX:**
  
* `rm [file_name]` 

**EXAMPLE:**

* `rm my_file`

```bash
 rm my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/35679bfb-04c4-4e3b-b5cd-f4e85d9fc905" />

---

* **`rm -rf`** - To **delete a folder** (directory) in Linux. You can also use the **`rmdir`** command for the same purpose, but `rmdir` only works on empty folders, while `rm -rf` can **force-delete any folder along with its hidden contents**.


**SYNTAX:**

* `rm -rf [folder_name]`

**EXAMPLE:**

* `rm -rf my_folder`

```bash
rm -rf my_folder
```

**SYNTAX:**

`rmdir [folder_name]` 

**EXAMPLE:**

`rmdir newfolder`

```bash
rmdir newfolder
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/6c50249e-afd1-4158-a3f6-4d4a2385aa5e" />

---

* **`cal`** - To **see the calendar** of the current year or month. We can also **see calendars of past or future years** along with specific months by writing the year number and month number.

```bash
cal
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/75decda2-4326-43f7-a0a6-0c27c9ce8374" />

---

* **`ls -l`** - To **list all the contents** of a directory in the **long listing format**. It shows deep details like **file permissions, owner name, file size, and the exact date and time** the file was created or edited.

```bash
ls -l
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/20d7ca50-491a-4922-9b05-7425ff7a80c3" />

* You can also use **`ls -l <file_name>`** for **finding and getting information** about **only one file** (including hidden details).

**SYNTAX:**

* `ls -l <file_name>`

**EXAMPLE:**

* `ls -l file_A`

```bash
ls -l file_A
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/52d94319-8628-4a45-b06c-f204d2545846" />

---

* **`ls -lt`** - To **list all contents** sorted by **time and date** (newest files appear first at the top).

```bash
ls -lt
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7050b9ef-214a-4b10-9d66-7c55d80cff30" />

**NOTE:**

* In the screenshot, you can clearly see the **sorted date and time**, along with the names of the files that are **newly created or modified**.

---

* **`ls -ltr`** - To **list all contents** sorted by **time and date in reverse order** (newest files appear at the very bottom, making them easy to see without scrolling up).

```bash
ls -ltr
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/24a9ca76-d0be-493d-90a4-4a47e32cc3fc" />

**NOTE:**

* In the screenshot, You can clearly see the **newest files are appearing at the very bottom**.

---

* **`ls -lh`** - To **see information about our files and folders** in a manner that makes them **much easier to read**. In this command, **`h`** means **human readable**.


```bash
ls -lh
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f680aa0c-26fc-4c5f-832f-6dfd9cbe2c55" />

**NOTE:**

* You can clearly see that the **file sizes have changed into a human readable format**.

* You can **check other helpful flags and options** of `ls` by using the **`ls --help`** command.

```bash
ls --help
```

---

* **`bc`** - To **open a calculator-like system** in your terminal to do **basic calculations**. Generally, you will not get a visual calculator window. Instead, you will get a **clean platform inside your terminal** to perform mathematical equations. Press **`CTRL + D`** to exit the calculator and come back to your main terminal screen.
 
```bash
bc  
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/552a061d-745f-48af-8a8a-0532db518221" />

---

* **`--help`** - To **get help regarding any specific command**. You will write the main command first, followed by this help flag, to see all available options.

**SYNTAX:**
  
* `<command_name> --help` 

**EXAMPLE:**

* `ls --help` 

```bash
ls --help
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/24dd95f5-3a79-45d7-a280-ac82d06b64a0" />

---

* **`man`** - To **get the official manual** regarding any specific command. This command helps you by **providing full detailed information** about its uses, options, syntax, and real-world use cases. Press **`q`** to exit the manual screen and come back to your terminal window.

**EXAMPLE:**

* `man ls`

```bash
man ls
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/121c2e92-1727-4c92-b243-7b585fa03f68" />

---

* **`cd`** - Use this command to **change directory** or for surfing in multiple folders and directories . You can also use **`/`** for going or moving in multiple folders by describing path. This command will let you **access directories of current location**.Always remember to give the exact name of the folder you want to open. If you use this command alone (without typing any folder name), **it will instantly bring you back to your home directory (`~`)**. Note that directories and folders appear in a different color on the terminal.


**SYNTAX:**

* `cd [folder_or_directory name]`

**EXAMPLE:**  

* `cd folder`

```bash
cd folder
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/fc7fa4bb-0b3c-43d2-8db0-03a85c31e485" />

---

* **`whoami`** - To **know who you are** in this terminal. When you use this command, it will **return your username** through which you are logged in and working. The **`id`** command will **return other user identity details** like your user ID (**uid**), group ID (**gid**), and user groups.


```bash
whoami
```

```bash
id
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8c596326-7135-4241-8bac-efb0f41bf657" />

---

* **`uptime`** - Use this command to **check how many users** are currently logged in, the **exact time duration** for which the terminal/system has been running, and the **current system load average**.
 
```bash
uptime
```

**EXPECTED OUTPUT:** 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/35204fe9-0a3d-4811-b6ab-708bcdb1d4a3" />

---

* **`cd ../`** - Use this command to **go back one directory** from current location. You can use multiple slashes as per the number of folders or directories you are in to go back. In the **Expected Output**, i went to `folder` , then `newfolder` , then i went back one folder by using `cd ../` , then i went two folders back by `cd ../../` command , then i went upto `folderA` by describing its path from **home folder** .

**SYNTAX & OPTIONS:**

* `cd [folder_name]` - To **go inside a folder**.

* `cd ../` - To **go back one directory**.

* `cd ../../` - To **go back two directories**.

* `cd /foldername/foldername/foldername/` - By **describing path between slashes**, you can access your required folder.

**EXAMPLE:**

* `cd folder`

* `cd newfolder`

* ` cd ../`

* `cd ../../`

* `cd folder/newfolder/folderA`
 
```bash
cd folder
```
```bash
cd newfolder
```
```bash
cd ../
```
```bash
cd ../../
```
```bash
cd folder/newfolder/folderA
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/43305944-3f0c-495f-9a74-8b5f279e0c39" />

---

* **`mv`** - To move **files and folders** from one directory to another in Linux. We should give the exact name of the files and folders which we want to move. It moves them to the desired destination directory. You can also use this command to **change the name of files and folders** (rename them). We can also use the **`mv ../[file_or_folder_name]`** command to pull any folder or file into our current directory without manually going back.


**SYNTAX & OPTIONS:**

* `mv [file_name] [folder_or_directory]`.

* `mv [folder_or_directory_name] [folder_or_directory_name]`.
  
* `mv ../[file_or_folder_name] .` - You can **get any file or folder from any previous folders or directories** without going back by using the required number of `../` based on the location of files and folder.
  
* `mv [old_file or folder name] [new_file or folder_name]` -for **changing the name** of a file or folder.

**EXAMPLE:**

* `mv fileB my_folder`

* `mv folder mynewfolder` 

* `mv ../filenew .`

* `mv file_A file_AA`

* `mv folder FOLDER`

```bash
mv fileB my_folder
```
```bash
mv folder mynewfolder
```
```bash 
mv ../filenew .
```
```bash
mv file_A file_AA
```
```bash
mv folder FOLDER
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/eba6ae55-e775-4f90-824f-ec954a4d56d3" />

---

* **`cp`** - To **copy files and their contents** in Linux. The name of the source file should be written right after the command, followed by the destination folder or target file.

**SYNTAX & OPTIONS:**

* `cp [file_name] [folder or directory]`.

* `cp [file_name] [another file_name]` - For **copying only content** of one file to another file.

* `cp ../[file_name] .` - You can **get any file and its content from any previous folders** or directories without going back by using number of `../` as per the location of files or folders.

* `cp [file_name] [file_name]` - For copying the content as well as **creating new copy of file** with a different name.

**EXAMPLE:**

* `cp FILE new_folder`

* `cp FILE file_new`

* `cp ../fileC .`

* `cp file_new new_File`

```bash
cp FILE new_folder
```
```bash
cp FILE file_new
```
```bash
cp ../fileC .
```
```bash
cp file_new new_File
```

**EXPECTED OUTPUT:**

**FIRST TWO COMMANDS:** 

<img width="400" alt="Screenshot 2026-09-13 120616" src="https://github.com/user-attachments/assets/019ded80-8a35-471e-a5be-bbcfa9d61e5f" />

**LAST TWO COMMANDS**:

<img width="400" alt="Screenshot 2026-09-13 121310" src="https://github.com/user-attachments/assets/88e72df8-29f9-4a50-b6b8-33de27e63e92" />

---

* **`cat`** - To **read and view the content** of a file directly inside the terminal.

**SYNTAX:**

* `cat [file_name]`

**EXAMPLE:**

* `cat FILE`
   
```bash
cat FILE
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e0eb7c18-fea6-4a1e-84bb-379bd1d71796" />

---

* **`less`** - To **read large files** comfortably. It provides better features than the `cat` command, allowing you to scroll through text and **search for specific words** easily. Instead of filling all your terminal screen, it opens the file in a **temporary full-screen reader view inside the terminal**. Press **`q`** to quit this view and return to your clean terminal.


**SYNTAX:**

* `less [file_name]`

**EXAMPLE:**

* `less file`

* `less fileB`

```bash
less file
```
```bash
less fileB
```

**EXPECTED OUTPUT:**

**Output of Smaller File (file):**

<img width="400" alt="Screenshot 2026-09-14 124048" src="https://github.com/user-attachments/assets/5e83c81d-388a-4977-ad3e-3f022e631394" />

**Execution of Bigger File (fileB):**

<img width="400" alt="Screenshot 2026-09-14 124404" src="https://github.com/user-attachments/assets/3fdd1856-cb9f-414e-90c9-6592bdff44a0" />

**Output of Bigger File (fileB):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/84e2ac39-7acf-4c39-9d32-4c14a3933996" />

**NOTE:**

* **`/`** & **`?`** **for Searching:** Press `/` to search text from **top to bottom**, press `?` to search from **bottom to top**, and press `n` to find the next match until it shows **`Pattern not found`** (it will come written at the very bottom when there will be no another match).

* **Navigation Keys:** Press **`SHIFT + G`** to instantly go down to the **last line of the file**, and press `P` to jump back up to the **first line**.

* **Easy Exit:** Press `q` anytime to instantly **quit file reading** and come back to your clean terminal screen.

* **Interface:** This command opens your big files in a **temporary full-screen reader view** inside the terminal instead of filling all your normal command history.

**This Is How You Will Search specific information with `/` `?`:**

<img width="400" alt="Screenshot 2026-09-14 124546" src="https://github.com/user-attachments/assets/8779c41a-b356-422e-937b-e14a9ac08fb7" />

<img width="400" alt="Screenshot 2026-09-14 124631" src="https://github.com/user-attachments/assets/5cb522c6-265a-4b9a-8bd9-96fbbbe88dbc" /> 

---

* **`more`** - To **read a file page by page** or line by line. Press **`ENTER`** to scroll line by line, and press the **`Down Arrow`** from the keyboard to scroll page by page. It also shows the **exact percentage of the file you have read** at the bottom of the terminal screen. Press `q` to quit **file reading**.


**SYNTAX:**

* `more [file_name]`

**EXAMPLE:**

* `more fileC`

* `more fileB`

```bash
more filec
```
```bash
more fileB
```

**EXPECTED OUTPUT:**

**Output of Smaller File (fileC):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ffd5900e-f2eb-44e4-bf0e-175fea7ed90a" />

**Execution of Bigger File (fileB):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2b02a7c4-96e6-49c9-b98e-9ef89c6166c1" />

**Output of Bigger File (fileB):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cd960e68-86d9-4375-a826-c1048128c7b6" />

**NOTE:**

* **File Opening Rule:** This command opens the file **inside your terminal**, not in a separate reader window like the `less` command.
  
* **File Size Requirement:** This page-by-page reading method will **only work on big files** and will not execute on small text files as usual, as you can see in one of the screenshots.

---

* **`nano`** - To **create and edit text files** very easily inside the terminal. It provides a built-in text editor platform where you can directly start typing your notes or code. If the file name you enter does not exist, `nano` will **automatically create a brand new file** for you.


**SYNTAX:**

* `nano <file_name>`

**EXAMPLE:**

* `nano fileB`

```bash
nano fileB
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b4bb1cf4-0d0b-49ba-9c35-c42a38751af8" />

**NOTE:**

* Check my **dedicated nano editor guide** for more information, useful tricks, and to edit files like a pro.

---

* **`vim`** - To **edit files inside the terminal**. It is the **upgraded version of the traditional `vi` editor** and provides much better functions, though the basic core working is identical for both. It opens a highly powerful terminal-based file editor platform.

**SYNTAX:**

* `vim <file_name>`

**EXAMPLE:**

* `vim myfile`

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/16fee3e4-2baa-42bd-bbc5-0cf578909b9d" />

**NOTE:**

* Check my **dedicated vim editor guide** for more information and useful tricks to edit like a pro. You **cannot directly type text in the `vim`/`vi` editor** upon opening and you might face configuration errors if you do not know the modes. If you want a deep dive into `nano` or `vim` editors, please check our separate comprehensive manuals; the info provided here is a quick reference layout.

---

* **`grep`** - Its full form is **Global Regular Expression Print**. It is used to **search for specific words or patterns inside files**. It will search the text and instantly return all the lines containing that specific word on your terminal screen.

**SYNTAX:**

* `grep 'word' [file_name]`

**EXAMPLE:**

* `grep 'A' fileB`

```bash
grep 'A' fileB
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d4977845-fcfb-4e35-b8e0-c805ea63e914" />

---

* **`egrep`** - To **search for multiple words and patterns** inside files at the same time. Write the name of the file and use the **pipe or vertical bar (`|`)** symbol to separate and search multiple target words at once. It will **highlight** all the searched words.


**SYNTAX:**

* `egrep 'word1|word2|word3' [file_name]`

**EXAMPLE:**

* `egrep 'A|G|H|J|C' my_file`

```bash
egrep 'A|G|H|J|C' my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7786c024-df89-4096-ae2c-1558449cd580" />

---

* **`history`** - To **get the full history of all commands** you have executed on the terminal till date. You can also use the **`history | grep`** command to **search for a specific command** name that you ran in the past. The word `grep` is used here because it helps in filtering and searching for that exact command from your history list.

**SYNTAX: (history | grep command)**

* history | grep [command]

**EXAMPLE:**

* `history | grep ls`

 ```bash
history
```
```bash
history | grep ls
```

**EXPECTED OUTPUTS:**

**Output of `History` Command**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9ad0c766-9528-4803-90d6-c73f2dc2efbf" />

**NOTE:**

* You can scroll up, to see previous or very old used commands.

**Execution of `History | grep ls` Command**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/753aff03-cc8b-451c-90fd-11eb23331dd9" />

**Output of `History | grep ls` Command**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f5ce97b7-bde8-40b5-954b-6215fc200902" />

---

* **`gzip -k`** - Use this command to **zip and compress a file**. It reduces the size of your big file, which helps us **share or store them easily** without wasting storage space.

**SYNTAX & OPTIONS:**

* `gzip [file_name]`

* `gzip -k [file_name]` - To create a compressed version and **keep the original file also**.

* `gzip -d [compressed_file_name]` - To **decompress** the file.

* `gunzip [compressed_file_name]` - Another command to **decompress** the file.

**EXAMPLE:**

* `gzip new_file`

* `gunzip new_file.gz`

```bash
gzip new_file
```
```bash
gunzip new_file.gz
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a0aeee8d-c24a-4ec4-886d-812674f5592d" />

**NOTE:**

* **`gzip` vs `gzip -k`**: If you use only gzip, it will delete your original file after creating the compressed version. But **gzip -k will keep your original file** safe along with the compressed version (`-k` means **Keep input files**).

* **Decompressing Files:** Use **`gunzip`** or **`gzip -d`** to decompress and **get back your original file**.

* **Visual Color:** The compressed version file has a **`.gz` extension** at the end, and it usually **appears RED in color** inside the terminal.

---

* **`sort`** - Use this command to **sort your unsorted file contents**. If you have a file in which you have A-Z letters but they are unordered, then you can use the `sort` command to **arrange them in their correct order**. You can also use the `sort -r` command to **reverse the content** of your file (Z-A order).


**SYNTAX:**

* `sort <file_name>`

* `sort -r <file_name>`

**EXAMPLE:**

* `sort file_A`

* `sort -r file_A`

```bash
sort file_A
```
```bash
sort -r file_A
```

**EXPECTED OUTPUTS:**

**Output Of `sort file_A` Command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/dd7da3de-c520-4639-9b93-f51f5189df45" />

**Output Of `sort -r file_A` Command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c749cf05-6018-4ea3-bc3c-7f988bb14600" />

---

* **`sort | uniq`** - Use this command to **sort the contents of your file** and instantly **remove all duplicate (copy) contents** at the same time. If you have a file containing multiple identical entries or matched names, you can use the `sort | uniq` command to arrange them in order and **keep only unique entries** to view specific information.

**SYNTAX:**

* `sort <file_name> | uniq`

**EXAMPLE:**

* `sort file | uniq`

```bash
sort file | uniq
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8074f1ec-48ee-49ca-8e54-265b7931bd2f" />

**NOTE:**

* In the screenshot, the `file` originally contained the letters `A S D F G S D F X C V B`. In this layout, there were **duplicate (matching) characters** for `S`, `D`, and `F`. When I executed the `sort file | uniq` command, all those **duplicate copies were automatically removed**, leaving only single, unique characters arranged in alphabetical order.

---

* **`wc -l`** - Use this command to **check how many lines of content** a file contains. Write the exact name of the file after the flag to **get the total number of lines** instantly.

**SYNTAX:**

* `wc -l <file_name>`

**EXAMPLE:**

* `wc -l file`

 ```bash
wc -l file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/15f3a0d8-c8ca-4185-b2df-d399b3198014" />

**NOTE:**

* The number `12` is the number of **lines** that contain the `file`.

---

* **`split -l`** - Use this command to **split a big file into smaller files** based on a specific number of lines per file. If you have a file containing `10` lines or more, you can split it into multiple smaller parts as per your requirement. The newly generated files will be **automatically named by the system** as `xaa`, `xab`, `xac`, etc.


**SYNTAX:**

* `split -l <number_of_lines> <my_file>`

**EXAMPLE:**

* `split -l 4 my_file`

```bash
split -l 4 my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/65599a16-7cf7-4d35-9a2e-06f96c0ac34c" />

**NOTE:**

* In the screenshot, I **split the file into 3 smaller files** by separating its total content of **12 lines** into **4 lines per file** (`12 / 4 = 3` files).

---

* **`alias`** - Use this command to **get relief from writing long commands** in your terminal. This command acts like a **small shortcut hack for long commands**, but you can also use it for normal short commands.

* **A Practical Example**: If you do not want to write even the `ls` command again and again, you can create an alias like **`alias l='ls'`** or replace it with another word like **`alias c='ls'`**.
  
You can use this command as per your own choice and comfort. Now, when you type `l` or `c` instead of the full command, it will instantly **show you the output of your customized command**. Always remember that this alias is a **temporary shortcut** for the current session.

**SYNTAX:**

* `alias [shortcut_name]='[original_command]'`

**COMMAND EXAMPLE:**

* `alias sys='systemctl list-units --type=service --all`

```bash
alias sys='systemctl list-units --type=service --all'
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0f17412a-1359-45a7-b101-a4c2b3ef6eb6" />

**NOTE:**

* **Alias Execution Proof:** In the screenshot, I created a shortcut named `sys` for a very long command regarding system services. When I executed `sys` in the terminal, it instantly returned the exact same detailed output on the screen.

* **Syntax Precision:** Always avoid adding extra spaces between the characters or around the equal-to (`=`) sign while creating an alias, otherwise the shell will throw a configuration error.

---

* **`cmp`** - To **compare two files byte by byte** to check if their contents are identical or different. Write the names of both files that you want to check.

**SYNTAX:**

* `cmp <file_name1> <file_name2>`

**EXAMPLE:**

* `cmp file my_file`

```bash
cmp file my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ee85cb89-5b7e-42e6-90d4-f339919ece4a" />

**NOTE:**

* **How to read the output:** In the screenshot, the terminal returns `file my_file differ: byte 11, line 6`. This means that both files are identical up to the first 10 bytes, but the **very first difference (mismatch) between them is found at byte number 11, which is located on line number 6**.

* **Silent Rule:** If both compared files are **100% identical and have the exact same content**, the `cmp` command will return absolutely nothing and bring you straight back to the normal blank terminal prompt.

---

* **`diff`** To **find and display the exact line-by-line differences** between two text files. It analyzes both files and clearly shows which lines need to be added, modified, or removed to make them identical. You can also use the **`diff -u`** command to get a much more accurate, unified layout that provides extra context with **`+`** and **`-`** symbols.

**SYNTAX & OPTIONS:**

* `diff <file_name1> <file_name2>`

* `diff -u <file_name1> <file_name2>`

**EXAMPLE:**

* `diff file my_file`

* `diff -u file my_file`

```bash
diff file my_file
```
```bash
diff -u file my_file
```

**EXPECTED OUTPUTS:**

**`diff file my_file`:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4c966ebc-35ad-4f79-9369-88affdb881b9" />

**`diff -u file my_file`:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ae7c9c7b-e091-4203-a81b-f3d0bcf111bd" />

**NOTE FOR `diff` COMMAND:**

**Understanding Normal diff Output:** When you run the normal `diff` command, it uses symbols like `a` (add), `c` (change), and `d` (delete) along with line numbers (e.g., `5c5` means line 5 of the first file needs to change to match line 5 of the second file). The `<` symbol points to the content of the first file, and the`>` symbol points to the second file.

**NOTE FOR `diff -u` COMMAND:**

**Understanding Unified (-u) Output:** The `diff -u` command produces a much cleaner format. Lines that are identical in both files remain normal, lines that are present only in the first file are marked with a minus `-` sign, and lines that are newly added or present only in the second file are highlighted with a plus `+` sign.

---

* **`which`** - This command is used to **check and locate the exact path of executables**. Executables mean the files, commands, or installed software applications that we execute in the Linux terminal to perform our tasks. It is highly useful to check whether a specific application or command is **installed in your system or not**.

**SYNTAX:**

* `which <command_name>` 

**EXAMPLE:**

* `which ls`
    
```bash
which ls
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2df07e05-fb18-4f14-9251-cb820ffbb7d6" />

---

* **`whereis`** -This command is more helpful than `which`, because it shows you some additional information along with **its** path like, **its** manual guide path, **its** service path etc.
 
**SYNTAX:**

* `whereis <command_name>`

**EXAMPLE:**

* `whereis python3`

```bash
whereis python3
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9967f0bb-c36c-497d-86fb-452624ec4e7d" />

**RECOMMENDED:** 

* `whereis` -For **getting** all information about executables.

---

* **`zip`** - This command is used to **zip or compress multiple numbers of files** at the same time. This command helps us to easily pack, manage, and compress multiple target files into a single archival folder. Usually, the zipped version of files appears **red** in color with extension `.zip`.

**SYNTAX:**

* `zip <custom_file_name.zip> <file_names>`

**EXAMPLE:**

* `zip myfiles.zip file my_file`
  
```bash
zip myfiles.zip file my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/5a11f343-87f2-4ac4-82ef-983ddac7ab8e" />

**NOTE:**

* **Backup and Recovery:** If you somehow delete your original files by mistake, you can simply **unzip their zipped version** (`.zip`) and your original files will come back instantly.

* **Original Files Status:** Creating a `.zip` archive **does not delete or modify your original files**; it safely creates a compressed copy while leaving the original data untouched.

---

* **`unzip`** - Use this command to **unzip and extract multiple files** from a compressed zip archive. It will extract all the hidden files present inside that one single zipped file. You can also use the **`unzip -l`** command to **see the stored information** about files (like their date, time, names, numbers) **without unzipping them** in your system.

**SYNTAX:**

* `unzip <custom_file_name.zip>`

* `unzip -l myfiles.zip`

**EXAMPLE:**

* `unzip myfiles.zip`

* `unzip -l myfiles.zip`
  
```bash
unzip myfiles.zip
```
```bash
unzip -l myfiles.zip
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d10061bc-4db2-4f75-9fba-f33cecf0ef42" />

**NOTE:**

* **System Message:** In the screenshot, the terminal asks **replace file? [y]es, [n]o, [A]ll, [N]one, [r]ename**. This happens because the files inside the archive already exist in the current folder.

* **The 'y' Option:** Pressing `y` confirms that you want to overwrite and replace the old file with the freshly extracted version from the zip archive.

---

* **`tar -czf`** - This command is used to **compress and pack entire folders** together in Linux. In this layout, the flag `-c` **stands for create** a new packed file, `-z` **compresses the file** to reduce its size, and `-f` **specifies the name** of your customized output file.

**SYNTAX:**

* `tar -czf <custom_file_name.tar.gz> <folder_names>`

**EXAMPLE:**

* `tar -czf myfolder.tar.gz my_folder new_folder`

```bash
tar -czf myfolder.tar.gz my_folder new_folder
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/5eecb1be-60e7-4301-bacb-9ebb2497e323" />

---

**NOTE:**

* **Backup and Recovery:** If you somehow delete your original folders by mistake, you can simply **decompress compressed version** (`.tar.gz`) using `tar -xzf` command and your original folders will come back instantly.

* **Original Files Status:** Creating a `.tar.gz` packed folder **does not delete or modify your original folders**; it safely creates a compressed copy while leaving the original data untouched.

---

* **`tar -xzf`** - This command is used to **decompress and unpack folders** in Linux. In this layout, the flag `-x` **stands for extract** or open the packed folder, `-z` **filters it through gzip** to safely uncompress it, and `-f` **specifies the file name** that you want to open.

**SYNTAX:**

* `tar -xzf <custom_file_name.tar.gz>`

**EXAMPLE:**

* `tar -xzf myfolder.tar.gz`

```bash
tar -xzf myfolder.tar.gz
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/80aecf1d-f1c7-4544-8037-5a4dd0ff561a" />

---

* **`find`** - Used to search for files in Linux. Whenever you need to locate a specific file on your system, you can use the **`find`** command. You can also use a **wildcard (`*`)** to search for files that end with a specific extension, such as **`.csv`** or **`.txt`**.

**SYNTAX & OPTIONS:**

 * `find /path/ -name <file_name>`

 * `find /path/ -name *."<file_extension>"` (*Note:* For searching multiple files using wildcards without errors.)

 **EXAMPLE:**

 * `find ./ -name fileB`

 * `find ./ -name *.csv`

```bash
find ./ -name fileB
```
```bash
find ./ -name *.csv
```

**EXPECTED OUTPUTS:**

* **`find ./ -name fileB`**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c62f215f-8a79-47f6-b1a3-c027d44f0704" />

**Breakdown Of The Output:**

* In the screenshot, the `find ./ -name fileB` command successfully located the file named `fileB`.
Here, `./` represents the **current directory (location)**. This tells the system to start searching from the current folder, because `fileB` was saved inside another sub-folder (`./my_folder/fileB`).

* **`find ./ -name *.csv`**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c3d0d040-ecef-4d23-95f1-84e9bff6ed13" />

**COMMON ERORRS:** 

 <img width="400" alt="image" src="https://github.com/user-attachments/assets/077496c1-6219-46c1-9c00-8e0f00cdfdd6" />

* **The "paths must precede expression" Error:**
In the screenshot above, searching for files using an unquoted wildcard (`*.txt`) caused a `find: paths must precede expression error`. However, running the same command with `*.csv` worked perfectly without any error.

* **Why did this happen?**

This happens because of how the **Linux shell** handles wildcards without quotes:

* **For `.txt` files:** There were multiple files with the same extension (`file.txt` and `hello.txt`) in the directory. The system got confused because the shell expanded `*.txt` into multiple file names before running the command, which broke the syntax of the find command.

* **For `.csv` files:** There was only one `.csv` file (`hello.csv`) in the folder. Since there was only one file, the command layout remained valid and executed successfully.

**TO PREVENT ERROR:**

You can use the following command to prevent clutter in your output and avoid unwanted files from sub-folders (like the `snap` directory). Using this flag ensures the command only returns files from your current folder.

* **Understanding `-maxdepth`:** This option defines the search depth or the number of folder levels the command will look into. You can specify exactly how deep you want the search to go.

**SYNTAX:**

* `find <path> -maxdepth <levels> -name "<pattern>"`

**EXAMPLE:**

Search only within the current folder (`multiple files of .txt`):

* `find ./ -maxdepth 1 -name "*.txt"`

```bash
find ./ -maxdepth 1 -name "*.txt"
```

**EXPECTED OUTPUT:**

* **With `find ./ -name "*.txt" command`:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c92a2edc-933a-4637-9a35-8a4009c9112d" />

**Output Breakdown:** As shown in the first screenshot, running the command without **limiting depth** (levels) brings up every single `.txt` file on the system, including deeply nested files inside hidden `snap` and application folders.

* **With `find ./ -maxdepth 1 -name "*.txt" command` (only current folder):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ff11b227-573f-40d6-a7b4-edd747886732" />

**Output Breakdown:** In the second screenshot, setting the **depth level to 1** ensures the system searches only inside the current folder. It successfully lists `hello.txt` and `file.txt`, completely ignoring any sub-folders.

* **Using 2 maxdepth levels (current folder + one more level down):**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cb93e9a1-5c15-4671-bd3a-095ce9657053" />

**Output Breakdown:** In the third screenshot, increasing the **depth level to 2** allows the command to search the current folder and go one level deeper into immediate sub-folders. This cleanly discovers the `file my.txt`` located inside `./my_folder/`.

---

* **`script`** - Use this command to **record and log your terminal session**. It acts like a screen recorder but inside a text format. When you execute this command, it will **automatically save all the commands you run** and their outputs into a text file named **`typescript`**. It is highly useful for beginners to **save and track their practice work**. You can simply type **`exit`** to stop the logging mode anytime.

```bash
script
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c1b4e082-0ee9-436f-952d-9125ea01c424" />

* In the screenshot, I first executed the **script** command to start recording. After running random commands like `pwd` and `whoami`, I typed `exit` to complete the logging session. When I opened the automatically generated file using the **`cat typescript`** command, it perfectly **displayed my entire previous work** along with proper timestamps.

---

* **`wget`** - This command is used to **download files directly from the internet** from the terminal. You just need to paste the exact URL (link) of the file or software application after the command. By default, it saves the file with its original internet name, but you can easily use the **`wget -O`** flag to **change and customize the output file name** during download.

**NOTE:-** You can get the official **URL link** of your required software or program directly from their website.

**SYNTAX:**

* `wget <URL_of_file>`

* `wget -O <custom_file_name> <URL_of_file>`

**EXAMPLE (Best Practice):**

* `wget -O my_java.txt https://javadl.oracle.com/webapps/download/AutoDL?BundleId=253978_d564311dd56c4871a465018788e32a1f`

```bash
wget -O my_java.txt https://javadl.oracle.com/webapps/download/AutoDL?BundleId=253978_d564311dd56c4871a465018788e32a1f
```

**WHY USE THIS? (Best Practice):**

* **Direct Renaming:** You can use `wget -O` directly to download the file and change its name at the same time.

* **Single File Only:** It saves only **one file** with your custom name. **No extra or messy URL-named file** will be downloaded or saved to your directory.

**PRACTICAL EXAMPLE OUTPUT:**

* **Executing the command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/44731a81-f438-4b1d-8903-ed3d6e1e8df2" />

* **Proof Of Name Change:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9bf2ae40-32cc-4a80-a31c-739fe9e39d1c" />

---

* **`locate`** - use this command to find or locate a file. This command takes out the file for you from database instead of from directories or folders. You have to use another command `updatedb` also. you created a new file and you forgot in which directory or folder you made or put it, then you can use locate command to find it, but you have to use `updatedb` command because, it will take out file from database and if you did not update your database locate command will not work, so update your database before using locate command, because it does not take out fresh(new) created command.  Use `sudo updatedb` for ubuntu linux OS. Fill your password and update it.

**EXAMPLE:**

* `locate file`

```bash
locate 
```
```bash
updatedb 
```

**EXPECTED OUTPUT:**


* **`apt`** - Used to install applications or packages in **Linux Ubuntu**. This package manager is specific to Ubuntu and Debian-based systems. If you are using **Fedora, CentOS, or RedHat**, you should use `yum` or `dnf` instead. Always combine `apt` with the `sudo` command because installing software requires root (administrative) access.

**SYNTAX:**

* `sudo apt <command> <package_name>`

**COMMON COMMANDS:**

* **Install a package:**

```bash
sudo apt install
```

* **Update the package list (fetches latest versions available):**

```bash
sudo apt update
```

* **Upgrade all installed packages to their latest versions:**

```bash
sudo apt upgrade
```

* **Remove/Uninstall an installed package:**

```bash
sudo apt remove
```

* **Checking All The Installed Packages:**

```bash
apt list --installed
```
 
**IMPORTANT NOTE ON RUNNING `apt` COMMANDS:**

* **Password Authentication:** When you run any `sudo apt` command, the terminal will prompt you to enter your system password to authorize root access. Your typing will not be visible on the screen for security reasons; just type your password and hit **Enter** to start the process.

* **Verifying the Installation:** Once the command completes successfully, you can verify if the package was properly installed by using either the `which` or `whereis` command.

---

* **`dpkg -l`** - Used to check whether specific packages or applications are installed on your system, both before and after installation. This is the low-level package manager for **Debian-based Linux systems (like Ubuntu)** to manage `.deb` files. It is especially useful for managing offline installation files. If you run `dpkg -l` alone, it will scroll through a massive list of all installed packages, so you can combine it with tools like `grep` or `less` depending on your needs. Press `q` to quit package reading.

---

**SYNTAX:**

* `dpkg -l <package_name>` *(For viewing a single specific package)*
 
* `dpkg -l | grep <package_name>` *(For searching all related packages matching a keyword)*

* `dpkg -l | less` *(For scrolling through the entire package list page by page)*

---

**EXAMPLES & BREAKDOWN:**

* `dpkg -l accountsservice`

**Use:** Shows info only for the **exact** package named `accountsservice`.

**Result:** Displays its exact version and status headers.

* `dpkg -l | grep accountsservice`

**Use:** Searches the whole system for the word `accountsservice`.

**Result:** Lists the main package **plus all its related files and libraries**.

* `dpkg -l | less`

**Use:** Opens the entire list of installed packages cleanly.

**Result:** Stops the terminal from scrolling down too fast. You can use arrow keys to read and press `q` to exit.

* See the output of these three commands down below.

---

```bash
dpkg -l accountsservice
```
```bash
dpkg -l | grep accountsservice
```
```bash
dpkg -l | less
```
---


**EXPECTED EXAMPLE OUTPUTS:**

* `dpkg -l accountsservice`

 <img width="400" alt="image" src="https://github.com/user-attachments/assets/8ae5736f-4cbe-4400-9549-c5fbfd50123e" />

* `dpkg -l | grep accountsservice`

<img width="400" alt="image" src="https://github.com/user-attachments/assets/5e0f0dab-44e0-4557-b5c3-f04852cd903e" />

* `dpkg -l | less`

<img width="400" alt="image" src="https://github.com/user-attachments/assets/07769ed4-f220-4119-8e76-9f020564525a" />

---

* **`head -n`** - The head command is used to read the beginning of a file in Linux. It helps you display a specific number of lines from the top of a file. If a file contains **50 lines** and you only want to read the top 10 lines, you can use the `head -n` command. Here, `n` stands for the number of lines you want to view.   

**SYNTAX:**
  
* `head -n <file_name>`

**EXAMPLE:**

* `head -5 hello.txt`

```bash
head -5 hello.txt
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/68810d4f-6249-46a3-b40a-7e5bdd318a8d" />

---

* **`tail -n`** - Use this command to read the **last lines** of a file. If you have a file containing 50 lines and you want to read only the last 10 lines, you can use the `tail -n` command.

**SYNTAX:**

* `tail -n <file_name>`

**EXAMPLE:**

* `tail -5 hello.txt`

```bash
tail -5 hello.txt 
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e2e21014-f4eb-47ff-8dd3-8d7e02482c20" />

* `apt` - Use this command to manage packages in linux. The benefit of using this command is that , when we install packages or applications from internet , instead of from computer then, it manages all work itself and install them. But when we use `dpkg -l` command, then it will not install packages from internet, it can not do this work. So, use `apt` for installing and `dpkg -l` for checking packages it they are installed or not. You can also use `apt` for checking packages if they are installed or not, but it will give you a warning due to unstable cli of apt.
**Syntax:**
`sudo apt install [package or application name]`  Use this for installing , instead of `dpkg`
`apt list --installed` (for checking all the installed packages)
`dpkg -l` (for checking all the installed packages with more readability and easyily)
`dpkg -l `|` grep [package or application name]`

dpkg shows only installed packages, from dbkg database, in better format

apt shows installed packages , from apt cache , a little bit complex machine language, but we can use grep to see single packages for checking.

apt list shows installed + uninstalled packages, from ubuntu repository, to see all the avalable packages that are uninstalled and installed packages.
apt cache pkgnames , to see only names of packages, from apt cache, scripting, grep to names search from them.

* **`systemctl`** - Some applications run as a service, such as **Nginx**, **Apache Web Server**, or **SQL**. To check the status, stop, or start a service, we use the `systemctl` command. We must use **`sudo` (root)** privileges to start or stop a service because it changes the system state. However, checking the status only shows whether the service is running or not, so it does not require `sudo`.

**SYNTAX & OPTIONS:**

* `systemctl status <application_name>`

* `systemctl stop <application_name>`

* `systemctl start <application_name>`

* `systemctl list-units --type=service --all` - *To list all the services.*

**EXAMPLE:**

* `systemctl status ufw`

```bash
systemctl status ufw
```
```bash
systemctl stop
```
```bash
systemctl start
```
```bash
systemctl list-units --type=service --all
```

**NOTE:**

* I did not provide examples for the **start** and **stop** functions because they can cause sudden changes to the system. The **`ufw`** service stands for **Uncomplicated Firewall**. Services and applications may differ across different systems and distributions (distros). These examples are based on **Ubuntu**.

**EXPECTED OUTPUTS:**

* **`systemctl status ufw` command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ec6d14bc-ce55-4e3f-8c73-38305f35b1ee" />

* **`systemctl list-units --type=service --all` command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8639e69b-ab5d-4584-8ca9-a8375086e339" />

* You can use `grep` and `less` with the `systemctl list-units --type=service --all` command like this:

* **To see all the services one by one:**

```bash
systemctl list-units --type=service --all | less
```

* **To list only a specific file:**

```bash
systemctl list-units --type=service --all | grep <service_name>
```

---

* **`awk -f`** - This command is used to print some specific column from a file.

**SYNTAX:**

* `awk -F , '{print $3}' file.csv`

**COMMAND BREAKDOWN:** 

* **`awk`**: The text-processing utility.
* **`-F`**: The field separator flag.
* **`,` (comma)**: Used here because `.csv` files are comma-separated.
* **`print`**: The command to output data.
* **`$ followed by a number`**: Represents the column/field number (e.g., `$3` means the 3rd column).
* **`hello.csv`**: The name of the target file.

**EXAMPLE:**

* `awk -F , '{print $3}' hello.csv`

```bash
awk -F , '{print $3}' hello.csv
```

**EXAMPLE OUTPUTS:**

* **The `.csv` file looks like this:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/af003720-6c1c-4e16-8348-8996fab7837b" />

* Everything is separated by commas (`,`), such as `id`, `firstname`, `lastname`, `gmail`, `email`, and `profession`.


* **The `awk -F , '{print $3}' hello.csv` command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/86c8c642-8239-4d07-8ba5-80fef60cb4ca" />

* The `lastname` field was the third column in the `hello.csv` file, which the command successfully extracted and printed.

---

* **`cut -c`** - Used to cut starting words or characters from every line. It extracts the content vertically.


**SYNTAX:**

* `cut -c<n>-<n> <file_name>` - *Where `n` stands for the character position or range.*

**EXAMPLE:**

* `cut -c1-2 hello.csv`

```bash
cut -c1-2 hello.csv
```

**EXPECTED OUTPUT:**

* **Following content is in `hello.csv` file:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/898af25c-e08d-475b-abf0-2f2db40a5673" />

* **The `cut -c1-2 hello.csv` command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e1eccdd3-9455-42d9-ba52-927e827819ed" />

* You can clearly see in the screenshot that it printed the exact **first and second characters** from every line.
 
---

* **`sed -n`** - Used to display a specific line from a file.

**SYNTAX:**

* `sed -n '<n>p' <file_name>` - *NOTE: Fill the number of line you want to print before the letter `p`.*

**EXAMPLE:**

* `sed -n '4p' hello.csv`

```bash
sed -n '4p' hello.csv
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d0745fc1-3a27-4f85-a75c-79fe8f112086" />

* We can use `sed 's/from/to/g' <file_name> command to replace a specific word within a file.

**COMMAND BREAKDOWN:**

* `s`: Stands for substitute (change).
* `from`: The original word you want to replace.
* `to`: The new word you want to insert.
* `g`: Stands for global (replaces every occurrence in the line, not just the first one).

**EXAMPLE:**

* `sed 's/barbie/brice/g' hello.csv`

```bash
sed 's/barbie/brice/g' hello.csv
```

* In the example above, i asked it to change (substitute) `barbie` (`from` word), to `brice` (`to` word) in `hello.csv` file.

**EXPECTED OUTPUT:** 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/dd0ca76d-cf5a-4c95-9c1a-76882918e01f" />

**Can We Change Single Word Also?**

**Ans** - yes. 

* Just remove the `g` from the command like this:

```bash
sed 's/barbie/brice/' hello.csv
```

---

* **`tr`** - Used to **translate** or **delete characters** from a file. It is highly useful when you want to convert text to **uppercase** or **lowercase**, change **punctuations**, swap **digits**, or **delete specific characters** within a file.

---

**SYNTAX:**

* `tr '[:lower:]' '[:upper:]' < <file_name>` - *(To change letters to uppercase or lowercase)*

* `tr '[:punct:]' '<new_character>' < <file_name>` - *(To change punctuation)*

* `tr '[:digit:]' '<new_digit>' < <file_name>` - *(To change digits)*

* `tr -d '<characters_to_delete>' < <file_name>` - *(To delete something)*

* `tr 'old_character' 'new_character' < <file_name>` - *(To replace or swap something)*

---

**EXAMPLE:**

* `tr '[:lower:]' '[:upper:]' < file.txt`

* `tr '[:punct:]' ',' < file.txt`

* `tr '[:digit:]' '1' < file.txt`

* `tr -d '1234' < file.txt`

* `tr '1234' '4321' < file.txt`

---

```bash
tr '[:lower:]' '[:upper:]' < file.txt
```
```bash
tr '[:punct:]' ',' < file.txt
```
```bash
tr '[:digit:]' '1' < file.txt
```
```bash
tr -d '1234' < file.txt
```
```bash
tr '1234' '4321' < file.txt
```

---

**EXPECTED OUTPUT:**

* **`tr '[:lower:]' '[:upper:]' < file.txt`:**
<img width="400" alt="Screenshot 2026-10-30 190324" src="https://github.com/user-attachments/assets/5dcd95ae-67d9-41ca-8218-a185fdf9ea08" />

**NOTE:**
* In the screenshot, you can see that I changed **lowercase letters to uppercase (capital) letters**. You can similarly change uppercase letters to lowercase by placing the **upper** column first.
---

* **`tr '[:punct:]' ',' < file.txt`:**
<img width="400" alt="Screenshot 2026-10-30 190356" src="https://github.com/user-attachments/assets/f81d2643-c489-48c4-894e-8017c7cf583a" />

**NOTE:**
* In the screenshot, you can see that I changed the punctuation content (`@#$`) to a comma (`,`), and all the punctuation signs there are changed to commas. Use this tool carefully, as you can see it has also changed my **`-` (dash) sign to a comma (`,`)**.

---

* **`tr '[:digit:]' '1' < file_name`:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/33aca197-51a4-4b94-a086-a5281058637b" />

**NOTE:**
* You can see that I changed all the digits (`1234`) to `1111`. Even,I wrote only a single `1`, it changed all four digits. **Why?** Because the `tr` command pads the last character of the second set, repeating it to match the length of the first set (which had **4 digits**).

---

* **`tr -d '1234' < file.txt`:**
<img width="400" alt="Screenshot 2026-10-30 190510" src="https://github.com/user-attachments/assets/be4caf3d-898f-40e0-8954-426c213cefe4" />

**NOTE:**
* In the screenshot, you can see that I successfully deleted the numbers `1234` from the file. As a result, the numbers next to the `Digit` row have been removed perfectly.

---

* **`tr '1234' '4321' < file.txt`:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/93ca6adb-36c2-4910-90ce-f6218ed288af" />

**NOTE:**
* This one is slightly different because `tr` does not replace words; it replaces individual alphabets, digits, or punctuations by mapping them one by one. Here, I successfully mapped `1->4`, `2->3`, `3->2`, and `4->1` (`1234` to `4321`).

**See the following output for clearance:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/be0ba823-9a0c-4ff1-a0e5-ffdf34b27549" />

* I wanted to replace `apple` with `orange`. But as mentioned before, `tr` replaces character-by-character, not proper words. It mapped `a->o`, `p->r`, `l->a`, and `e->n` (leaving `g` out), which completely ruined the content of that line (turning `lowe`r into `nowgr` and `apple` into `oaang`).

* **I think I have cleared everything up pretty well for all of you, and the concept is now easy to understand.**

---

* **`truncate -s`** - Used to **extend** (increase) or **shrink** (decrease) the size of a file.

**SYNTAX:**

* `truncate -s <size> <file_name>`

**EXAMPLE:**

* `truncate -s 100m my_file`

```bash
truncate -s 100m my_file
```

---

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7f3ecfba-a8c7-433a-965f-b686e971a4a9" />

* As shown in the screenshot, the original size of `my_file` was **18 bytes** (created on Oct 31). After running the `truncate -s 100M my_file` command, the size was successfully increased to **100 MB**. Similarly, you can easily change the size to Kilobytes, Gigabytes, or Terabytes by using the `K`, `G`, or `T` characters.

---

**FOLLOWING ARE SOME REAL WORLD USE CASES:** 
* **Testing Purposes:** Developers or software engineers use this command for testing. Specifically, it helps verify whether a new **app** can successfully download files, handle large network traffic, or parse large datasets. You can easily adjust the size of these empty dummy files to test for smooth execution.

* **Managing Server Logs:** This command is widely used to manage **server log files**. If these log files grow too large, simply deleting them could trigger application errors or crash processes. Instead of deleting the files entirely, we can safely reduce their size to **zero bytes** in a single second using this command.

**WARNING:**
* If you have an important data file of **`100m`** (`100 MB`) and you reduce its size to `50m` or lower, the command will **permanently delete the file data*** to shrink the file. Always use this command carefully on live or important data file. But, if you increase **`100M` to `200M`**, **your original data will remain 100% safe and untouched**. The system simply extends the file by adding empty **null bytes (`\0`)** to the end, this is known as a **Sparse File**.

---

* **`echo`** - To display a line vertically.

**SYNTAX:**

* `echo <line> | fold -w1`

**EXAMPLE:**

* `echo HARSH | fold -w1`

```bash
echo HARSH | fold -w1
```

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-11-02 133602" src="https://github.com/user-attachments/assets/8e946d2d-e132-46b1-9df0-c88398a90caa" />

---

* `sudo su` - This command is used to gain root user access in **Ubuntu**. Type `sudo su` and enter the password for your current logged-in user, once you are finished with your tasks, type `exit` or press `Ctrl + D`. Since you will have root user access, you must work with caution, because accidental **deletions or downloads** could cause problems as you get access to everything.

```bash
sudo su
```

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-11-02 135315" src="https://github.com/user-attachments/assets/1848a87e-07e8-4819-adda-d7a76833020e" />

---

* **`ssh`** - This command is used to access **remote servers**.

**SYNTAX:**

* `ssh <user-name>@<hostname_or_ip> [-p <port>]`
  
**EXAMPLE:**

* `ssh harsh@127.0.0.1 -p 2222` (*I used `ip address` here.*)

```bash
ssh harsh@127.0.0.1 -p 2222
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c752ed32-698b-4deb-bbd5-b6f6daa9b7db" />

* You can see in the screenshot that I am running **Linux** within the **Windows OS**, and everything has been set up successfully.

**IMPORTANT NOTE:**

**Methods:** There are 2–3 ways to connect to a **remote server**. The standard method is `ssh username@IP_ADDRESS` which connects via default Port `22`.

**Why `-p 2222`?** In my setup, I used VirtualBox NAT Port Forwarding on custom Port `2222` to do local host connectivity. That is why, I used the command `ssh harsh@127.0.0.1 -p 2222`.

**Don't Worry!** If you are using standard network setups (like Bridged Mode or Cloud VPS), the default syntax will work directly. Check out my separate detailed guide on VirtualBox Networking Modes for a complete breakdown!

---

**REAL WORLD DIFFERENCE:**

* In real corporate world, you can access a remote server via ssh commands by renting cloud on platforms like aws, azure (microsoft), gcp (google cloud) directly through your default Os terminal without any software like virtualbox.

* If you want to access any server from your windows Os too, but without aws, and other platforms then you must install virtualbox software to access other servers via ssh command. Because, you cannot access different servers directly from windows or other default Os without any cloud platform like aws.

* So, we should download a software according to our target Os to access it.

 **So this is a point of difference between Software access and platform access like aws and others.**

 **SY**

   app direct windows, macos, terminal se, command chalakar ip add karke bina koi software download kiye, vm banaye , remote server access kar sakte ho, bas humein '-i' jiska matlab hota hai identity file iski key bannani padti hai, kyunki jab hum oracle , aws ya kisi bhi remote server ko access karte hain, toh humein key provide hoti hai, path isliye dena padta hai, taaki hum keh sakein ki ye key hai isse remote server ka taala khol do, server ke anadr hum apna saara kaam kar sakte hain, 24/7 access milta hai, jab hum laptop band kar dete hain, toh hum backend pe sabke liye live hi hote hain..

* `scp ` - is command ka use remote linux server par files ko copy karne ke  liye hota hai. scp file user@hostname:/tmp/ , scp ka matlab hai secure copy jo ssh ke zariye encrypted way se transfer hoti hai, tmp ka matlab hai file server ke tempo folder mein jaakar save hogi, agar server key based hai toh usmein key (-i my.pem) lagana padta hai, agar folder pura bhejna ho, toh -r recursive ka use karein scp ke baad.., key tab use hoti hai jab aap kisi server provider ke website par apna a/c banate ho aur fir server use karte ho, locally aap ne oracle vitua; box instal karke server use kar rahe ho, toh sirf password hi kaafi hota hai, kyunki vo aapke saamne hai, uske components touchab;le hai, jabki remote server us, uk mein data centre mein hai..


---

* **`chmod`** - The `chmod` (Change Mode) command is used in Linux to **assign and modify file or directory (folder) permissions**.
When you execute the `ls -ltr` command, Linux displays a detailed list of files along with their data, ownership, and permissions.

**TERMINAL EXAMPLE:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2a54c792-b390-4aaa-81b7-a48a6d8e6698" />

* The very first part (like **drwxr-xr-x or -rw-r--r--**) shows the **Permissions** of that file.

**PERMISSIONS BREAKDOWN:**

* The first character shows the type: **`-`** means a **normal file** and `d` means a folder/directory.
* **User / Owner (`rwx`):**
**Who:** The person who **created** the file.
**Letters:** **r** (Read), **w** (Write), **x** (Execute).
**Meaning:** The owner can open the file, change it, and **run the file's code**.

* **Group (`rw-`):**
**Who:** A **team or group of users** on the same system.
**Letters:** **r** (Read), **w** (Write).
**Meaning:** Group members can see and edit the file, but cannot run it.

* **Others (`r--`):**
**Who:** Any other **user logged** into this local Linux machine.
**Letters:** **r** (Read) only.
**Meaning:** They can only see or read the file. They cannot **change it** and **cannot run** it's code.
   
**Important Note:**
**Deep Dive Video Below!**
File permissions are very important for **Linux security**. It has many more things like numbers (example: **chmod 755** or **chmod 400**). To keep things simple, I have made a separate video for this.
 
* **Watch the detailed video below to see how to use these commands practically!**

---

upar wala method symbolic tha, ab hum numerical method karenge, 
numeric method mein stanadrad 4 , 2 , 1 , 0 use hota hai..
4 user ko describe kart hai , ye koi user ke numbers nhi hain, bas users chahe kitne hon bas un sabko 4 se describe kiya jaata hai, 2 hai group , aur 1 hai other , aur 0 yaani koi permision nhi kisi ko bhi, for example , agar aap groups , ya other party ko access dena chahate hain, toh aap krenge - chmod 755, 7 ka  matlab (read 4, write 2, execute 1), yaani user sab kuch kar sakta hai, dusre no. par groups aa gaye, 4 yaani read , aaur 1 yaani execute (4+1=5), aur aise hi third party ko bhi 5 yaani read and write ki permsion hai. 
ek hota hai -644 - ismein 6 yaani 4+2 (read , write) for user, 4 yaani read for groups as well as other members.

NOTE: aap permissions requirement ke hisaab se de sakte hain, upar batayi gayi example s 755 (for scripts, softwares etc.) and 644 (for documents, files etc.)industry mein mostly use hoti hain, isliye unke prority de gayi lekin aap permissions zarroorat ke hissab se set karte ho, ye 700 ho sakti hai 7 yaani  (4+2+1 , r + w + x) baaki groups aur others 0 hain yaani unko koi permission nhi hai, toh at the end ye sab aapke upar hai..

---

* **`chown`** - The `chown` (Change Owner) command is used in Linux to **change the owner of a file or folder**.
To use this command, you must have `root` access or **admin power**.

**SYNTAX:**  

* `chown <new_owner> <file_name>`

**EXAMPLE:**

* `chown root my_file`

```bash
chown root my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3dd3968f-d823-4d8f-a063-6a45887a0bf9" />

---

* note : chmod chalane ke liye hamesha root user (sudo) ki zaroorat nahi hoti. Agar aap apni khud ki banayi hui file ki permission badal rahe hain, toh aap normal user se bhi chmod chala sakte hain.Lekin agar aap kisi system file ya dusre user ki file ki permission badal rahe hain, ya fir file ka owner badal rahe hain (chown / chgrp), toh Root Access (sudo) compulsory hai.

---

* **`chgrp`** - The `chgrp` (Change Group) command is used in Linux to **change the group owner of a file or folder**. Just like changing the file owner, you need **root access** (`sudo su`) to make these changes. 

**SYNTAX:**

* `chgrp <new_group> <file_name>`

**EXAMPLE:**

* `chgrp root my_file`

```bash
chgrp root my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/12174253-2135-4f2c-9847-196ab3cf357f" />

---

* **`free`** - The `free` command is used in Linux to **check system memory information**.
It tells you how much **RAM** and **Swap memory** is currently used, how much is free, and how much is available.

**WHAT IS `swap` MEMORY?**

* **The Problem:** When you run too many heavy tasks, your main RAM can become full or exhausted.
* **The Solution:** To stop your system from crashing, Linux takes some space from your SSD or hard drive and uses it as **Virtual RAM** (unreal memory). This space is called **Swap Memory**.
* **The Catch:** Swap memory keeps your system running, but it makes the computer **slow** because hard drives and SSDs are slower than actual RAM.

**OTHER OPTIONS:**

When you run the `free` command alone, it shows all the numbers in kilobytes. This can be very hard for humans to read and understand quickly.
To solve this problem, you can use these helpful options:

* **`free -h` (Human Readable):** This option automatically changes the numbers into Megabytes (**M**) and Gigabytes (**G**). It makes the data very easy and clean to read.
* **`free -th` (Total Values):** This option does two things at once. It shows the memory in a human readable format and adds a **Total row** at the very bottom. This row combines your total **RAM** and total Swap memory together so you can see your complete system capacity.

```bash
free
```
```bash
free -h
```
```bash
free -th
```

**EXPECTED OUTPUT:**

* **`free` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/cc50f8fb-dcb1-4293-a577-dc39d29d80b8" />

* Shows memory data in **Kilobytes**. It is hard for humans to read quickly.

---

* **`free -h` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/cf21d89a-96ba-4da0-8069-27d5cccd0535" />

* You can see that, it converted numbers into `Gi` (Gigabytes) and `Mi` (Megabytes). It is very easy to read.

---

* **`free -th` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/c2eb63c9-a312-4f46-8b1b-7a616bdae572" />

* Shows data in easy format and adds a `Total` line combining **RAM** and Swap space at the bottom.

---

* **`top`** - The top command is used in Linux to **view live server information**. It shows real-time (live) memory usage, **CPU stats**, and a list of running processes. Press `q` to exit it.

**IMPORTANT INFO:**

* **CPU Usage:** Look at the `%Cpu(s)` line. The number before `id` shows the idle CPU (CPU not in use). Subtract this number from `100` to get your actual active **CPU usage**.
* **RAM Status:** The `MiB Mem` line shows your total server RAM, how much is free, and how much is currently used.
* **Swap Status:** The `MiB Swap` line shows your virtual memory status. If the used value is zero, it means no swap space is active.
* **Process List:** The table at the bottom shows active processes. Each row displays how much CPU (`%CPU`) and RAM (`%MEM`) a specific process ID (`PID`) is using.

**OTHER INFO:**

* **`PID` (Process ID):** Every running task gets a unique identification number. You can use this number to stop or kill a specific process.
* **`USER`:** This shows the name of the Linux user who started or owns this specific task (example: `harsh` or `root`).
* **`PR` (Priority):** This is the internal priority given by the **Linux kernel** to this task. Lower numbers mean higher priority.
* **`NI` (Nice Value):** A value that lets you manually **change a task's priority**. Negative numbers make it faster, positive numbers make it slower.
* **`VIRT` (Virtual Memory):** The total amount of memory that the process has asked for. It includes RAM, Swap, and shared files.
* **`RES` (Resident Memory):** The actual amount of physical **RAM** that the process is currently using right now.
* **`SHR` (Shared Memory):** The amount of memory that this task is sharing with other processes on the system.
* **`S` (Process Status):** The current state of the task. For example, `R` means Running, `S` means Sleeping, and `I` means Idle (not in use).

```bash
top
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3c617838-ae44-4466-9de0-b3b557e3c1f4" />

* This table gives you deep inside data about every **active application** so you can find out which user or program is causing **system load**.

---

* **`du`** - This command is used to check disk utilization—that is, to see how much disk space is being consumed by various files and folders. On the left side of the folders and files, you will see some numbers, that is the amount of disk usage by each of them.

**OTHER OPTIONS:**

* `du -h` - To see disk usage numbers in human readable format.
* `du --max-depth=1` - To see the clean format summary of your files and folders located in disk. The number of depth describes how deep it will go to give you output of files and folders.
* `du --max-depth=1 --exclude={snap,desktop,.config}` - To remove unnecessary folders and files like snap, desktop, config etc.

**NOTE:**

* You can change the depth of files and folders as you own requirement. I used 1 for only an example. Also, you can change those names of folders and files (snap, desktop, config) as your own, because sometimes we need these folders and files.

```bash
du 
```
```bash
du -h
```
```bash
du --max-depth=1
```
```bash
du --max-depth=1 --exclude={snap,desktop,.config}
```

**NOTE:**

* We can also use du --max-depth=1 command for removing extra folders and files like snap, desktop, config, and it will work well, but still, it may show you some of those files and folders. So, to remove all of them properly, you can use --exclude flag.

**EXPECTED OUTPUTS:**

* **`du` command:**
<img width="400" alt="Screenshot 2026-11-04 121130" src="https://github.com/user-attachments/assets/ead0d306-6963-419e-b5b8-22e37a300cf2" />

* I shared the output of du to all of you only to show the difference of using alone, and with flags like max-depth and --exclude. You can clearly see the rush of so many unnecessary folders and files there in the screenshots.


* **`du -h` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/d44c4d43-9e4a-4000-bdd9-2336575cb77f" />

* The white highlighted column is the disk usage amount.

---

* **`du --max-depth=1` command:**
  <img width="400" alt="Screenshot 2026-11-04 122632" src="https://github.com/user-attachments/assets/00ffdea6-fd71-47f6-ab80-620487e8f008" />

* You can see, that all the rush has gone. But, the number of files and folders are very less. Because, i used the depth 1, so it did not went too deep to give me output. If you use depth 2 here, then the number of folders and files will increase.

---

* **`du --max-depth=1 --exclude={snap,desktop,.config}` command:**
<img width="400" alt="Screenshot 2026-11-04 123047" src="https://github.com/user-attachments/assets/77e45dbf-d043-472a-8523-fb66a60651c4" />

* As you can see that, the folders of snap, .config have been removed successfully.

---
  
* **`df`** - This command is used to display disk space information, such as the amount of space used, the amount available, the percentage used, etc. df -h can be used for better readability in Gb, Mb, or K.

```bash
df
```
```bash
df -h
```

**EXPECTED OUTPUT:**

* **`df` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/2fd203bb-4532-4bc8-a826-29d58afaa656" />

* **`df -h` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/814013ab-7ef2-4ae8-b0d1-3ec45a5088bc" />

---

**`df` command INFO BREAKDOWN:**
* **Filesystem:** This indicates which part of the disk it is. On a cloud server, you will see a name like `/dev/sda1` or `/dev/nvme0n1p1` at the very top (this is your main hard disk).
* **Size:** It shows the total amount of size the file can hold.
* **Used:** It shows how much of the total size is occupied by data or used.
* **Avail:** It shows the available storage of the file.
* **Use%:** It shows the total amount of file size occupied in percentage.
* **Mounted on:** In Linux, attaching folders to a specific location is called "mounting." There is a root (/) directory that contains everything—software, commands, and so on.
There is also a `tmpfs` filesystem where all the **junk** goes; it contains nothing from the actual root (/) directory on the hard disk, only temporary items are stored there.

**NOTE:**
* root directory is single **`/`** as you can see in the screenshot.

----

## SYSTEM INFO ##

**WHAT is System Info?**

In Linux, 'system info' acts as an identity or information card and a 'health card' that provides information about the state of your operating system and the hardware on which your system is running on. It covers hardware specifications, including details about the CPU, RAM, SSD, and system architecture (e.g., whether the system is 64-bit (x86_64) or ARM (aarch64)).

It also includes information regarding software and the operating system, such as the OS distribution and release version, kernel, hostname, current operational and performance status, system uptime, load average (CPU load), and total running time.

**IMPORTANT COMMANDS:**

* **`hostname`** - to check hostname of your linux server, means the name of your vm (virtual machiine).

```bash
hostname
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/1697e2a0-3c2e-4859-b6b3-67dc73619a5c" />

---

* **`lscpu`** - This command is used to check CPU/core/thread info.

```bash
lscpu
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2fb0ec0f-e6e1-429f-ae74-c3127fafa071" />

---

* **`arch`** - This command is used to check the system's architecture.

```bash
arch
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8286c55e-6a3b-4f11-9797-b628cc95d0ba" />

---

* **`lsblk`** - This command is used to view a list of storage devices and disk partitions.

```bash
lsblk
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/945b4fab-319e-44b5-8310-8f772792eed7" />

---

* **`uname -a`** - This command is used to check your Linux Kernel details. It tells you the exact kernel version and hardware type of the machine. The normal machine name (hostname) can be changed easily by anyone. If you want to know the true, hidden details of the inner system, you use uname -a.

```bash
uname -a
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a220c67b-a410-487d-8b3e-93e405420b4b" />

---

* **`cat /etc/os-release`** - This command is used to check your OS Distribution (like Ubuntu, Mint, or CentOS). In Linux, the /etc folder is the main box where all system settings files are kept. It is a file that saves your OS name and version in simple key-value pairs (like NAME="Ubuntu").

**SYNTAX:**

* `cat /etc/<file_name>` - (*To find other system files.*)

```bash
cat /etc/os-release
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/02757bc3-39de-4f52-9dcd-9dd109d915d1" />

---

**MAIN DIFFERENCE:**

* uname -a tells you about the internal Linux Kernel (the engine).
 
* cat /etc/os-release tells you about the external OS Brand (the car model, like Ubuntu).

---

**UNDERSTANDING LINUX PROCESSES:**

**PROGRAM & PROCESS:**
To understand them easily, think of your favorite Video Game.

**What is a Program?**

* A program is like a Game CD sitting inside its box on the shelf.
* Like Game CD, it is just code resting quietly on your hard disk or SSD (storage).
* It does not use any RAM or CPU because it is doing nothing.

**What is a Process?**

* A process is like actually playing the game on your computer.
* Like playing game on computer, When you click or run a program, Linux wakes it up (linux wakes the program to make it a process !!).
* It moves the code into the RAM and starts using the CPU. Now it is alive and running!

**UNDERSTANDING INFO:**

* **PID (Process ID):** A unique number assigned to every running process (like a roll number).
* **PPID (Parent Process ID):** The ID of the main program that started this current process.
* **Owner:** The user account whose permissions are being used to run this process.
* **Resource Allocation:** The exact amount of RAM and CPU cycles given to the process to do its work.
* **State:** The current mood or status of the process. For example:
**R** = Running actively.
**S** or **D** = Sleeping (waiting for data).
**Z** = Zombie (a dead process waiting to be cleaned up).
**T (Stopped):** Paused by the user or system (example: using Ctrl + Z).
**Extra Flags (Symbols) `info`:**
`+:` Process foreground mein chal raha hai (aapke active terminal session par).
`<:` High priority process.
`N:` Low priority process.

***IMPORTANT COMMANDS:**

* **`ps -ef`** - This command is Useful for quick `PID` lookups and **scripting**. It Provides a static (frozen) snapshot list of all system processes. When you need to find the PID (Process ID) or PPID (Parent Process ID) of a specific application. You can also use pipe (|) and grep to see only a specific application's PID OR other info.

```bash
ps -ef
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/6972a044-667c-4476-8c16-f36b6b6678f4" />

**SYNTAX:**

* `ps -ef | grep <application_name>` (*For only a specific application.*)

**EXAMPLE:** 

* `ps -ef | grep ssh`

```bash
ps -ef | grep ssh
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/261c8c14-3400-4104-b51b-5180735d2235" />

* ssh is the secure shell for accessing remote servers.
Even, it looks like a lot of data, Linux filtered out hundreds of other processes and only showed these 4 lines because they contain the word ssh:
* **Line 1 (`sshd`):** This is the main background master service running under the root user (PID 1252) that lets people connect to this server.
* **Line 2 & 3 (`ssh-agent`):** These are small helper tools running under my user account (harsh) to manage my security keys.
* **Line 4 (`grep --color=auto ssh`):** This is actually my own searched command that I typed! Linux is so fast that it catches our search activity as a process too.

**NOTE:**

* The above explanation of the output is according to my searched application ssh, if you search other application then output might be different. I just explained you above, as the above thing can also occur to you, so it's for knowledge and not confuse.

---

* **`ps aux`** — This command is used to view memory, CPU percentage, and process states like sleeping, running etc. This also provides a static list, but it includes detailed information such as CPU%, MEM%, and STAT (process state: R, S, Z, T). When you need to check how much RAM or CPU a specific process is consuming, or to determine process state, usually Z (zombie) state of any process could be a problem. You can use pipe and grep for specific single search for this command also.

```bash
ps aux
```

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-11-07 151043" src="https://github.com/user-attachments/assets/a5fe77e3-2741-4ef2-927e-32cdae633eb5" />

**EXAMPLE:** (With pipe and grep)

* `ps aux | grep ssh`

```bash
ps aux | grep ssh
```

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-11-07 151523" src="https://github.com/user-attachments/assets/319c38ad-fc5c-4a25-8a76-dfd819d8d6e7" />

---

* **`top`** — This is used for basic live monitoring (available on every server). It displays a real-time/live summary of system resources (CPU, RAM, load average) and processes. When you are on a remote server where you do not have permission to install additional tools, you can use this command. It comes pre-installed on every Linux distribution.

```bash
top
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/76c84d6f-d8b4-4aa2-9a7b-f440668464d8" />

---

* **`htop`** — This is used as an interactive task manager (for daily use). It is used for daily system monitoring, checking the health of individual CPU cores, and terminating frozen apps directly—without needing to enter a PID. It is a visual, colorful, and interactive live monitoring tool. It Includes shortcuts like, F3 (Search), F5 (Tree View), and F9 (Kill) etc.

```bash
htop
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cabb77c4-6c23-4136-bb20-7dc63341ecf7" />

---

* **`pgrep`** - This command is used to find the PID (Process ID). It will not display a PID unless the process is actively running in the RAM. This command only displays the IDs of 'actively running' processes, including background services such as `cron` (an automation tool in Linux), `sshd` (for remote server access), `systemd` (the primary Linux manager that starts first), and `networkd`/`NetworkManager` (which handles internet and Wi-Fi connections). It covers user applications, software, running scripts etc.. If you run firefox  from your vm terminal, then it will also become a process.


**SYNTAX:**

* `pgrep <process_name>` (*To see only PID of a process.*)
* `pgrep -l <process_name>` (*To see name of the process with PID.*)

**NOTE:**
As you can see above in the example of ps -ef command (ps -ef ssh), there were 3 different processes from one name ssh, so in case, we want to know if there are other related processes from the same name, we can use pgrep -l <process_name> command.

**EXAMPLE:**

* `pgrep ssh`
* `pgrep -l ssh`

```bash
pgrep ssh
```
```bash
pgrep -l ssh
```

**EXPECTED OUTPUT:**

* **`pgrep ssh` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/b1c1d8d1-e821-428a-adad-8edc7995462d" />

* **`pgrep -l ssh` command:**
<img width="400" alt="image" src="https://github.com/user-attachments/assets/5e7847fc-1435-48a3-9eef-c9cf4bafdb70" />

---

**For which items can `pgrep` never show a PID?**
* Closed apps, Applications that are installed on your computer (such as VLC) but have not been opened. Files and folders, Items like a movie, a song, or a PDF file (e.g., `movie.mp4` or `notes.txt`) are not processes, therefore, they do not have a PID. Configuration tools (such as `ufw`), As mentioned earlier, tools simply modify settings and then immediately exit, they don't run continuously in the background. So, they do not have a PID that `pgrep` can display.

---

* **`kill`** - The `kill` command is used to **stop and terminate a running process**.
It removes the active process directly from the `RAM` using its `PID` **(Process ID)** number. It does **not delete** the actual program **file** from your hard drive or SSD.

**COMMON CONFUSION: `kill` VS `systemctl`**

Many beginners get confused between `kill` and `systemctl`, but they do completely different things:

* **`systemctl`** **(For Background Services):** This is used only for official background tools managed by the system (like an **Nginx web server**, **SSH**, or a **firewall**). You use commands like `systemctl stop <service>` to turn them off nicely. It cannot be used to close standard daily apps.

* **`kill` (For Everyday Applications):** This is used to close regular **programs**, **scripts**, or **apps (like Google Chrome, a Python code running** in the terminal, or any app that freezes) forcefully or normally. You just find its `PID` number and pass it to `kill`.

**Options & Conditions to Stop a Process:**

Linux gives you different ways to stop, force-close, or pause a process depending on the situation:

* `kill <PID>` **(The Safest Way):** This sends a gentle signal to the program to close nicely. It gives the app time to save its **files and data** before shutting down. Always use this as your first choice.
  
* `kill -9 <PID>` **(Force-Close):** Use this only when a program freezes or becomes **completely unresponsive**. It instantly **kills** the process from the `RAM` without saving any **files**. This should be used as a last option.
  
* `pkill <Process_Name>` **(Kill by Name):** If you do not know or want to check the `PID` number first, you can close the program directly by using its name (**Example:** `pkill firefox`).

* `pkill -9 <Process_Name>` **(Force Kill by Name):** This force closes a **frozen application** instantly by typing its name instead of its `PID`.

* `kill -STOP <PID>` **(Pause Process):** This does not close the process. It simply pauses or **freezes** it in time so it stops using the CPU.

* `kill -CONT <PID>` **(Resume Process):** This **unpauses** and **resumes** a process that you previously stopped with the `-STOP` signal.

**Use `sleep` command for testing:**

To show examples of `kill` and `pkill` without stopping important system tasks, we use the `sleep` command. Running it with an `&` **(ampersand sign)** sends it safely to the **background**. You can see in the examples and screenshots, how i used `sleep` command, it's very easy to practice `kill` and `pkill` commands.

* `kill 16944`
* `kill -9 16950`
* `pkill sleep`
* `pkill -9 sleep`
* `kill -STOP 17231`
* `kill -CONT 17231`

* Since `PID` numbers change every time on every system, I have listed only the **base commands** here. You can easily copy the exact **command name** from below (or can write by yourself), paste it into your terminal, and type your own **system's `PID` number** or name right after it.

```bash
kill
```
```bash
kill -9
```
```bash
pkill
```
```bash
pkill -9
```
```bash
kill -STOP
```
```bash
kill -CONT
```

* I did not provide exact **`PID` numbers** because your system will show different numbers. Do not try to **copy** any specific numbers from the examples. Just type **`sleep <seconds>s &`** to create your own safe background task, copy the base command from the **list** above, add your own `PID`, and start practicing!

**EXPECTED OUTPUTS:**

* **`kill 16944` command:**

<img width="400" alt="Screenshot 2026-11-08 140636" src="https://github.com/user-attachments/assets/68b53733-9f5b-4d51-bb1b-a5e230dce2d1" />

* **`kill -9 16950` command:**

<img width="400" alt="Screenshot 2026-11-08 140812" src="https://github.com/user-attachments/assets/10916aa0-f661-434f-afe3-14b6f0338b00" />

* **`pkill sleep` command:**

<img width="400" alt="Screenshot 2026-11-08 140848" src="https://github.com/user-attachments/assets/146c9589-3e5b-48ad-afb8-4fe77169438d" />

* **`pkill -9 sleep` command:**

<img width="400" alt="Screenshot 2026-11-08 141008" src="https://github.com/user-attachments/assets/8f222347-ad79-4012-940c-fca955f20079" />

* **`kill -STOP 17231` & `kill -CONT 17231` commands:**

<img width="400" alt="Screenshot 2026-11-08 142252" src="https://github.com/user-attachments/assets/52c9f3d2-a28b-47c5-abf7-7592a0ef8d7c" />
 
**IMPORTANT NOTE:**

* **Temporary Fix for Services:** When you use `kill` or `pkill` on system services (like `nginx` or a `java` application), it completely terminates the active running process right now. However, this is only true as long as the **PC stays on**.

* **The Restart Behavior:** Once you reboot or **restart** the system, Linux will automatically start these background services again.

* **How to stop them forever?** If you want to stop a background service permanently so that it never auto-starts after a reboot, you must use the `systemctl disable <service_name>` command instead.

----

## JOBS ## 

**What are jobs in Linux?**

In simple words, any command or program that we run in the terminal is referred to as a 'job.' Jobs come into play, for instance, when you are downloading a file while simultaneously working on coding. In other words, when we are multitasking, these jobs become significant, as they help us manage our multitasking activities.

**There are two kinds of jobs in linux:**
* **`fg` (foreground)** - When you run a command in the terminal and the terminal screen becomes blocked, you cannot execute the next command until that task is complete.

* **`bg` (background)** - In this, you can send a task or job to the background so that it completes there, while your terminal remains free for you to work on other tasks; the background task will eventually finish on its own.

**IMPORTANT COMMANDS:**

* `jobs` - The `jobs` command displays all jobs running in the background, as well as any paused jobs that are currently active.
  
* `CTRL + z` - This is used to pause a task that has been started; the task is then put into a 'paused' state.

* `bg` - This command is used to run a task in the background, allowing the terminal to remain free while the task continues to completion.
  
**SYNTAX:**
* `bg <%job_id>`

**EXAMPLE:**
* `bg `

```bash

```

**EXPECTED OUTPUT:**


* `fg` - This command is used to run a task in the foreground means, it will lock the terminal until the task completes.

**SYNTAX:**
* `fg &<job_id>`

**EXAMPLE:**
* `fg`

```bash

```

**EXPECTED OUTPUT:**


**IMPORTANT INFO:**

* [1]- = It depicts the first or previous job that we ran. In case, we ran two jobs one after the other in the bg and now when we will check by using jobs command, the job that we ran first will have the job id [1]-. This thing is same for all numbers. First, when we run a single job and check then there will be + sign after the job number[1]+, this is because this is our first job and now when we add one another job with the previous job, then output will come of two jobs like this- [1]- and [2]+. it will become - sign for the first one, thus depicting that it was our previous job and the second job will be depicted by + sign as it will be our current job and so on with other numbers like3,4,5,... according to our jobs.


 * `nohup ./script >dev/null &` - This command is used to run a script or program in the background. But, there is not written `bg` so, how it will run in the background? The ampersand sign (&) at the end of the command will run it in the background.

* `ip a` - This command is used to check the IP address; it reveals the IP address of your Linux server, which is a public IP.

```bash
ip a
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/29b9e312-6cfb-4033-998b-b6c3dc15f6d5" />


## HOW TO CHECK IF A WEBSITE IS ACCESSIBLE OR NOT ## **(Dealing with different websites from the terminal)**

 
* **`curl -I https://<website_name>`** - This command is used to check the HTTP status and determine whether a website is functioning correctly. If it is working properly, you will see an HTTP 200, 301, or 302 status code. If you get a 500 or 404 error, or a connection timeout, it means something is wrong.

**SYNTAX:**

* `curl -I https://<website_name>`

**EXAMPLE:**

* `curl -I https://google.com`

```bash
curl -I https://google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d39b07f5-008e-450b-b1ef-14c1dd03e3b6" />

---

* **`ping -c 4 <website_name>`** - This command is used to check whether a server is up or not; it sends small packets. We used `-c 4` to restrict it to sending only 4 packets—this is because, by default (or if run without this flag), the command would send a large number of packets. If the result shows 0 packets lost and provides a response time in milliseconds (ms), then everything is working as expected.

**SYNTAX:**

* `ping -c <packet_number> <website_name>`

**EXAMPLE:**

* `ping -c 4 google.com`

```bash
ping -c 4 google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d9c868e4-ef0d-467c-9cd9-e8ea52e10256" />

---

* **`wget --spider https://<website_name>`** - This command is used solely for verification purposes, without downloading anything; if the message "remote file exists" appears, it means everything is set. Essentially, it serves as a quick check for automated scripts.

**SYNTAX:**
* `wget --spider https://<website_name>`

**EXAMPLE:**
* `wget --spider https://google.com`

```bash
wget --spider https://google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d306e19f-27e6-46f8-8ae7-a6ad5ff06bc7" />

---

## UNDERSTANDING NETWORKING INFORMATION IN LINUX: ##

Networking information allows us to check the system's IP address, active network cards (interfaces), and internet connectivity. This is essential for configuring (setting) servers and cloud environments.

**UNDERSTANDING IP TYPES:**

**What are IPv4 and IPv6? (In Simple Terms)**

There are two versions of IP addresses: **IPv4** (the older version) and **IPv6** (the newer version).

**IPv4:**
**Appearance** – It consists only of dots and numbers, for example: 192.168.1.1.

Size – It is relatively small and easy to remember.

Total addresses – There were only 4.3 billion addresses available globally.

**IPv6:**
**Appearance** – It contains numbers, English letters (a–z), and colons; for example:2401:4900:8913:d8bd:ed30. 

Size – It is larger and more complex than IPv4.

Why was it created? – It was developed because the original 4.3 billion addresses were insufficient. It provides approximately 340 undecillion addresses—a virtually unlimited number.

**Networking information primarily consists of three key elements:**

**1.** **`IP Address`:** The digital home address of your computer (much like your physical home address, but for your computer on the internet).

**2.** **Network Interfaces:** The hardware on your computer (such as a Wi-Fi card or an Ethernet port) through which the internet connection enters your computer.

**3.** **Routing & Connectivity:** Checking whether your computer is able to communicate properly with internet servers.

**MAIN NETWORKING COMMANDS:**

* **`ip a`** — Its internet protocol version (IPv). Displays all network interfaces and their assigned IP addresses. This is the modern standard command in Linux.

* **`hostname -I`** — A quick command to display only the local IP address of your system in a single line.

* **`curl ifconfig.me`** — This is used to see Default Public IP (whichever internet you are using). Fetches and displays your Public IP Address (how your system is identified over the internet).

* **`curl -4 ifconfig.me`** - This is used to see smaller ip version like IPv4.

* **`curl -6 ifconfig.me`** - To view IPv6 only (useful for testing IPv6 connections).

* **`curl ifconfig.me/all`** - We can also use /all to see some other information about networking like ports, remote host, user agent etc.

```bash
ip a
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/29b9e312-6cfb-4033-998b-b6c3dc15f6d5" />

```bash
hostname -I
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/f44392b9-b31a-4a5e-bcb9-ead9a6bb0ff5" />

```bash
curl ifconfig.me
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/13e86a4e-0808-4863-a1b4-f63720e148f7" />

```bash
curl -4 ifconfig.me
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/0dd3747a-b43f-4634-ac8a-5f0e49ea1a31" />

```bash
curl -6 ifconfig.me
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/604e56d8-7113-4187-b087-4e83e3acabaa" />

Note: Agar aapke internet mein IPv6 active hai, toh curl ifconfig.me aur curl -6 ifconfig.me dono ka output same aayega, kyunki Linux default mein IPv6 ko hi priority deta hai.

```bash
curl ifconfig.me/all
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9e605cca-5a94-44b0-8cfa-4e7f317527f3" />

---

## UNDERSTANDING `ports` IN LINUX ##

Think of it in terms of a large apartment building:
* Suppose your computer is a large building. This building has a single main address, which we call an IP Address (for example, "Building Number 5").
* Inside this building, there are many individual flats (rooms), each with its own unique number. In the world of Linux, these flat numbers are known as "ports."

---

**How it works:**

When data from the internet reaches your computer (the building), it also needs to know which room (the port) it should go to. **For example:**

* If someone is opening a website, the data will go directly to room number 80 or 443 (Web ports).
  
* If someone is controlling the computer remotely (SSH), the data will go directly to room number 22 (the SSH port).
  
* The rule in Linux: Only one piece of software can "listen" on a specific port at any given time.

---

**The `ss -tuln` command:**

The **`ss -tuln`** command is the best and fastest way to check which **network ports** are open on your Linux system or server, and which services are currently running.

---

**What do the flags in `-tuln` mean?**

Here, **`ss`** stands for **Socket Statistics**, and each of the four letters (t, u, l, n) serves a specific purpose:

* **`-t` (TCP):** Displays all **TCP** connections (e.g., websites, SSH).
* **`-u` (UDP):** Displays all **UDP** connections (e.g., DNS, video streaming).
* **`-l` (Listening):** Shows only those ports that are currently **open and waiting for a connection**.
* **`-n` (Numeric):** Displays the **actual port number** instead of the service name (e.g., `22` instead of `ssh`), which makes the output appear faster.

---

**IMPORTANT INFO:**

* **`Netid` (Network ID):** This indicates the method used for data transmission. UDP refers to a fast but non-guaranteed connection (e.g., video calling), while TCP refers to a 100% secure and guaranteed connection (e.g., accessing a website).

* **`State`:** LISTEN: This means your computer is fully active on this port and is waiting for incoming signals (the port is open).

* **`UNCONN` (Unconnected):** This is typically seen with UDP ports; it means the port is active but is not bound to any specific, fixed connection.

* **`Recv-Q` (Receive Queue):** Shows incoming data waiting to be read by your app. **`0` is ideal**—it means your system is processing data instantly with no lag.

* **`Send-Q` (Send Queue):** Shows outgoing data waiting to be sent. **`0` means no traffic jam** (all data is being sent smoothly).

**Note on `LISTEN` State:** 

For `LISTEN` ports (like TCP), `Send-Q` shows a big number (such as `4096`). This is not stuck data—it is simply the **maximum limit** of new connections the port can hold in line at one time.

* **Local Address:Port (Your System):** Shows the IP address and port on **your** computer where the service is running.

* **Peer Address:Port (Remote System):** Shows **who** can connect to your service from the outside.

---

**Common Symbols in Peer Address:**

* **`0.0.0.0:*` (IPv4) or `[::]:*` (IPv6):** The `*` means **"Anyone"**. Your port is open and ready to accept connections from any IP address and any port.

* **Common Symbols in Local Address:**

* **`0.0.0.0:22` (TCP):** This is the SSH (Secure Shell) port. Since it is bound to `0.0.0.0`, it means you can log in to this Ubuntu system remotely from another computer.
  
* **`127.0.0.53%lo:53`** and **`127.0.0.54:53`**: This is Ubuntu’s local DNS (systemd-resolved), which translates website names into IP addresses. (`%lo` refers to the loopback interface).

* **`127.0.0.1:631`** and **`[::1]:631`** correspond to the printer service (CUPS). Since these are bound to `127.0.0.1` (IPv4 localhost) and `[::1]` (IPv6 localhost), only your own computer can access them.

* **`0.0.0.0:5353`** and **`[::]:5353`** are used for discovering devices on the local network (mDNS / Avahi).

**A Quick Tip:** If you run `ss -tun` (without `-l`), it shows active connections, and **Peer Address** will display the actual IP address of the remote server or website your system is currently talking to.

---

**COMMANDS & OPTIONS:**

* **`ss -tuln`** - To see all open ports.

```bash
ss -tuln
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b323d006-d053-45b0-bf85-13505204f3c4" />

* This is the half image of the terminal, this is just for checking or observing for you. Do check in your own terminals.

---

* **`ss -t`** - Shows only the active TCP connections on your server.

```bash
ss -t
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3c2095f6-fd01-462b-adb6-c3de59847299" />

The output is not showing any tcp connections, because i have no active tcp connections, so it is empty. Do check in your systems.

---

* **`ss -u`** - Shows only the active UDP connections on your server.

```bash
ss -u
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/99c1e7c9-c119-4a78-8793-fea10430d85f" />

* Unlike TCP, this output clearly shows an active background UDP connection (`bootpc` to `bootps`) used by my system to get an `IP` address automatically from the network.

---

* **`ss -tl`** - Displays only the TCP ports that are currently in `LISTEN` mode.

```bash
ss -tl
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/1212b6a9-97f6-4db1-bfa6-7bfc6fd5c5f1" />

You can see that it is showing all the active ready to listen ports.

---

* **`ss -ul`** - Displays only the UDP ports that are currently active.

```bash
ss -ul
```

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-11-13 154810" src="https://github.com/user-attachments/assets/98a00454-d01d-448c-855c-2cf86e23b0ed" />

**Why does it say `UNCONN` instead of `LISTEN`?**

**Connectionless Protocol:** Unlike `TCP`, `UDP` does not make a formal connection before sending data. Because it is connectionless, Linux shows open `UDP` ports as `UNCONN` (Unconnected) instead of `LISTEN`.

* **How to verify they are listening:** Look at the `Peer Address:Port` column on the right. Seeing `0.0.0.0:*` or `[::]:*` means the port is completely open and actively listening for incoming packets (data) from anywhere.

---

* **`ss -tun`** - It shows active connections, and **Peer Address** will display the actual `IP` address of the remote server or website your system is talking to.

```bash
ss -tun
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/e8864ca7-6aba-46a3-84a5-060db67de631" />

---

* **`sudo ss -tulpn`** - The sudo ss -tulpn command is the ultimate networking command. It acts like an X-ray machine to show all open ports, their exact port numbers, and which program is running behind them.

```bash
sudo ss -tulpn
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/fc755d2d-edaa-482d-a7c5-77188eaa999d" />

---

**Why do we need `sudo` with `ss -tulpn`?**

* **The -p Flag Restriction:** The `-t`, `-u`, `-l`, and `-n` flags work fine for a normal user. Linux hides **process names** from standard users for security reasons.

* **Full Visibility:** Adding `sudo` gives you admin permission. So, the `-p` flag can reveal the exact program name and `PID` running behind every single port.

* We can also use grep and pipe (|) with this command, if we want to check and see if a specific port is open or not.

```bash
ss -tuln | grep :22
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/56c7637f-9dbb-4a1d-be53-4a4f7a53fb64" />

* The system hides all other ports (like `53` or `631`) and highlights only port `:22` in **red**. You see two lines because `port 22` is open for both **IPv4** (`0.0.0.0:22`) and **IPv6** (`[::]:22`).

---

**What Is This Command Used For In Real World?**

**1**. **Security Check:** To verify that no unknown ports are left open on the system.

**2**. **Server Testing:** To check whether a new website or application (such as Nginx or MySQL) has started on the correct port.

**3**. **Troubleshooting Port Errors:** To identify which process is occupying a specific port when an application returns an *"Port already in use"* error.

**Note:** 

Previously, **`netstat -tuln`** was used for this purpose, but it is now considered outdated. On modern Linux systems, **`ss -tuln`** is faster, more advanced, and comes pre-installed.

---

## HOW TO CHECK IF A IP: PORT IS ACCESSIBLE OR NOT ##

* `nc` - The Netcat (nc) command (the best and most modern method) is often called the "Swiss Army knife" of Linux. It determines very quickly whether a port is open or closed.

**SYNTAX:**

* `nc -zv <IP_or_Domain> <Port_number>`

**EXAMPLE:**

* `nc -zv 8.8.8.8 53`

```bash
nc -zv 8.8.8.8 53
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/bc9c5228-3ecb-4b2f-8df9-2549acded068" />

* You can see that it says "Connection to `8.8.8.8 53` port [`tcp`/`domain`] succeeded!", which means the port is fully open. If you get "Connection refused" or "Timed out", then the `port` is either closed or being blocked by a **firewall**

---

* **`telnet`** - This command (a classic, time-tested method) is the most reliable and long-standing tool for any developer. To exit, you need to press `Ctrl + ]` on your keyboard and type 'quit'. If "Unable to connect" appears, the port is closed.

**SYNTAX:**

* `telnet <IP_Address_or_Domain> <Port_Number>`

**EXAMPLE:**

* `telnet 8.8.8.8 53`

```bash
telnet 8.8.8.8 53
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c0cce518-8414-4d0d-92eb-d4e851478478" />

**Understanding the Output Lines:**

**Escape character is '^]' (Just a Safety Warning):** Think of this as an emergency exit sign. Linux shows this message just in case you get stuck inside a server. If a connection stays open and freezes, you can press `Ctrl + ]` and type quit to **force-exit**.

**Connection closed by foreign host (Auto-Exit):** "foreign host" means Google's remote server (`8.8.8.8`). Since port `53` is only for quick **DNS** checks and we did not send any data, **Google's server** automatically closed the connection for us. Because the remote server closed it on its own, you were safely returned to your terminal without needing to press `Ctrl + ]` at all.

---

* **`curl`** - This command is used for **web ports** only, such as `80` or `443`. It checks if a website's door (port) is **open or closed**, and confirms if the **web page** is working fine without opening a web browser.

**SYNTAX:**

* `curl -I http://<IP_Address>:<Port>`

**EXAMPLE:**

* `curl -I http://142.250.183.46:80`

```bash
curl -I http://142.250.183.46:80
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/06b27b1f-ed94-4625-bf61-de248da3a1d3" />

* `HTTP/1.1 301 Moved Permanently`: This code shows that the server is alive and sending your request to the main website address.

* `Location: http://google.com`: This shows the new web address where the server is sending you.

* `Server`: `gws`: This shows the name of the server software working in the background (here, gws means Google Web Server).

---

**Important Note:**

**Automatic Moving:** Today, websites do not allow direct IP addresses or `http` links. They automatically send you to the safe `https://www` link. This automatic move gives a `301` code.
  
**Both Are Good:** Seeing either `200` or `301` means the server is active and working fine. If you want to see `200`, you can add -L which is **follow location** flag and run it like `curl -IL http://142.250.183.46:80` to follow the move.

```bash
curl -IL http://142.250.183.46:80
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/822db64d-ed51-4d69-b808-126e027ea136" />

**Why `301` comes first and `200 OK` comes second with `-IL`?**

When you add -L (Follow Location) like curl -IL, it tracks and shows you the complete two-step journey:

**Step 1 (`301` Moved Permanently at the top):** First, curl visits your given IP address (`http://142.250.183.46:80`). Google's server replies with `301`, which means **Please go to our main secure address (`https://google.com`).**

**Step 2 (`HTTP/1.1 200 OK` at the bottom):** Because I used `-L`, curl does not stop there. It automatically follows that **new address**, reaches the final Google homepage, and shows you `200 OK`, which means it is open and responding properly. You have reached the final page.

---

**Real World Uses of `curl`**

In real-world IT jobs (like DevOps and Cloud Engineering), servers do not have browsers like Chrome or Firefox. Engineers use curl every day for these main tasks:

**Website Health Check:** Quickly checking if a company website is live (`200 OK`) or crashed (`500 Error`) from the terminal.

**Firewall & Port Testing:** Confirming if web ports (`80` and `443`) are open and allowing outside traffic after setting up a new cloud server.

**Testing `APIs`:** Developers use `curl` to send test data and check if login or payment `APIs` are working properly.

**Downloading Files:** Downloading installation scripts, software packages, or files directly from the internet onto a Linux server.

---

## How to Trace All Hops (Hubs) in a Network Path

When you open a website, your internet data does not jump straight to that website in one step. Instead, it travels through many different routers and gateways (called **Hops**) on the way before reaching the final server.
Tracking this full path helps you easily find where the internet is getting **slow** or where the connection is breaking.

**COMMANDS:**

**`traceroute`** & **`mtr`**

* **`traceroute`** — This command maps the entire journey of your **network packet**, displaying the **`IP` address** of each router (hop) and the time taken (in **milliseconds**) to reach it.

**SYNTAX:**

* `traceroute <website_name>`

**EXAMPLE:**

* `traceroute google.com`

```bash
traceroute google.com
```

---

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4ee9c7eb-4c41-49a7-9852-3c43a91e7eca" />

**Why do we see `* * *` in the output?**

**Hop 1 (_gateway):** This is your local VirtualBox router (`10.0.2.2`), which replies immediately.

**The Stars (`* * *`):** By default, traceroute sends UDP packets. Many routers and **VirtualBox NAT networks** block these packets for security reasons. When a router does not reply, Linux shows `* * *`.

---

**Different Modes of traceroute & (Why `-T` works better)**

Firewalls often block normal network tests, which is why traceroute gives you three different ways to send data:

* **Default Mode (`UDP`):** Sends standard `UDP` packets. Because firewalls easily block `UDP`, this often shows stars (`* * *`).

* **`-I` Flag (`ICMP` Mode):** Sends ping style packets (`sudo traceroute -I`). It works great on some networks, sometimes strict firewalls still block it.

```bash
sudo traceroute -I google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/bb2f1019-274c-44c7-89d7-6bc4f5a20ca6" />

**Simple Breakdown of the Output:**

**`1e100.net` (`192.178.134.138`):** This is Google's official server domain name. **Fact:** `1e100` is a mathematical term for **Googol**.

**`19.204 ms`:** This shows the exact time (in **milliseconds**) it took for your data to reach Google's server.

**Why only `1 Hop`?** Because **VirtualBox's NAT network** handles the middle routing behind the scenes, it connects directly to the destination in a single visible step.

---

* **`-T` Flag (`TCP` Mode - Best Option):** Sends real web traffic packets (`sudo traceroute -T`). Since websites must keep their `TCP` web ports open for visitors, firewalls cannot block it, and your trace gets done easily.

```bash
sudo traceroute -T google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d824f969-d8f0-4674-acfd-088d215fa4f5" />

* As, you can see, the `-T` flag with the command also shows the required output and information.

---

**Did you notice the difference in `ip` addresses of `-I` & `-T` flags output?** 

Big companies like **Google** run thousands of **servers** at the same time. Their system automatically sends your request to whichever server is **free** at that exact second (this is called **Load Balancing**), so seeing slightly different **`IP` addresses** is 100% normal.

**Why `-T` is Evergreen & Best:** While `-I` **(ICMP)** works easily on most systems, strict firewalls can sometimes block it. On the other hand, `-T` **(TCP)** is evergreen and works almost everywhere because websites must keep `TCP` web ports open.

---

* We can also use `sudo traceroute -n -T -p 443 google.com` command. This command helps us to to see the ip of the server. In this case, we are asking it to trace the route to the google's web server `443`. We can also use this command to trace the exact server, as we did with 443 web server of google.

**THE FLAGS:**

* sudo - sudo helps us to see the routers information that are not shown by the system to non root permissions.

* -n - To see the numeric name e.g. ip of the server to which we will connect.

* -T - This is the flag for TCP connections. This is because, tcp connections helps us to see the ip of the routers and also, tcp connections are used when we are tracing https websites, ssh etc.

* -p - We write -p flag here because, we write the port number 443 here. If we don't write -p flag here then, it will give us error.

**SYNTAX:**

* `sudo traceroute -n -T -p <port> <website_name>`

**EXAMPLE:**

* `sudo traceroute -n -T -p 443 google.com`

```bash
sudo traceroute -n -T -p 443 google.com
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/3e51c4de-88ef-40d9-b84a-434662e4cb9f" />

* You can clearly see that it shows the ip of the server and time in ms also.

---

**Real World Uses of traceroute:**

In real-world IT jobs, engineers use traceroute like a traffic detective to check if there is any problem while connecting to a website or server:

**Finding Where the Connection Breaks:** If your website is down, traceroute shows the exact router (Hop) where the data stops moving. This tells you if the fault is in your server or in the internet provider's network.

* **Fixing Slow Websites (Latency):** It shows the exact time (ms) taken at each step. If one specific router shows a huge delay, you know where the internet traffic jam is happening.

* **Checking Firewall Blocks:** Engineers run sudo traceroute `-T` to make sure no firewall is blocking visitors from reaching their website.

---

**The `mtr` command:**

* **`mtr`** — `mtr` stands for **My Traceroute**. It is a smart, modern tool that combines both `ping` and `traceroute` in one place. It opens a live screen to show internet speed, delays, and data loss across every router (`hops`) on the path. (Press `q` to exit).

**SYNTAX:**

* `mtr <website_name>`

**EXAMPLE:** 

* `mtr google.com`

```bash
mtr google.com
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/82c987ac-72df-480f-98e3-5cbe75d7d910" />

**Simple Breakdown of the Columns:**

* **`Host`:** Shows the name or `IP` address of each router (`Hop`) on the path to the website.

* **`Loss%` (Packet Loss):** Shows the percentage of **data packets** that got lost on the way. `0.0%` means your connection is `100%` healthy with zero data drop.

* **`Snt` (Sent):** Shows the total number of **test packets** sent so far (here, `11` packets were sent).

* **`Last`:** The response time (in **milliseconds**) of the very last packet sent.

* **`Avg` (Average):** The average **internet speed/time** across all sent packets (`18.7 ms` in my case is very fast).

* **`Best`:** The **fastest** response time recorded during the test (`17.5 ms`).

* **`Wrst` (Worst):** The **slowest** response time recorded during the test (`20.8 ms`).

* **`StDev` (Standard Deviation):** Shows how **stable** the connection is. A low number (like `1.0`) means the internet speed is super steady and not jumping up and down.


**Interactive Key: Pressing D (Display Mode)**

When mtr is running, pressing the `D` key on your keyboard changes the numbers into a live visual ping graph.

**Expected Output:**

<img width="400" alt="Screenshot 2026-11-17 161706" src="https://github.com/user-attachments/assets/09cdd65d-f657-4f45-be03-02caf0af0083" />

**Simple Breakdown of this Graph View:**

* **Live Ping Dots (`.....`):** Each dot (`.`) represents one recent ping packet sent to the server (here, it shows the last `37 pings`).
  
* **Speed Scale at the Bottom:** Look at the `Scale:` line at the bottom. A simple dot (`.`) means the speed is super fast (`17 ms`). If the connection gets slow, the dots turn into **colored numbers or letters** (`1`, `2`, `3`, `a`, `b`, `c`).

* If the ping speed is `17 ms`, it prints a dot (`.`) as seen before the `17 ms`. If the speed jumps to `18 ms`, it prints a green `1`, and at `23 ms`, it prints a yellow `3` right inside that moving line. Observe the scale: point carefully, you will see that speed was 17 ms in my case and it printed ... dots in the pings section above. If there is 23 ms, then, it shall give me 3's on the ping line.

* **Packet Loss (`>` or `?`):** If a data packet gets **lost** on the way, you will see a **red** `>` or `?` symbol instead of a **dot**. Since all symbols here are dots (`.`), it proves the connection is **super fast** and `100%` stable.

* If a data packet gets lost on the way, a white > symbol pops up right inside that moving line of dots (like >.........>.........). Even though it is shown in red at the bottom Scale: just to highlight it, it appears as a normal white > in the live graph.

* The other keys like H- help describes the help section in which there are other flags for usage. R- Restart Statistics helps to restart or refresh the mtr window as it gives live data. q- quit helps us to quit mtr window.
  
* **Tip:** - mtr has 3 different display views. Press D twice (2 times) to cycle through the modes and return back to the normal numbers table. Following are the modes:

* **Pressing D (1st Time):** Opens the plain black-and-white graph view (no colors).

* **Pressing D (2nd Time):** Opens the Color Graph Mode, where numbers and letters light up in green, yellow, and pink so you can spot speed changes easily.
  
* **Pressing D (3rd Time):** Returns back to the normal numbers table.
When you will press the D second time, it may show you coloured pings of data as below:

<img width="400" alt="Screenshot 2026-11-17 163844" src="https://github.com/user-attachments/assets/965224ee-ddd5-4a36-b0bf-bd63796ca619" />

**Why did colors appear?** 

The 2nd D press enables full color mode, and since the ping speed slightly fluctuated between 18 ms and 30 ms, mtr used colors so you can spot slow spikes easily without reading every number.

**Interactive Key: Pressing O (Order of Fields)**

When mtr is running, pressing the O key lets you customize which columns appear on the main table and in what order.

**Expected Output:**

<img width="400" alt="Screenshot 2026-11-17 164618" src="https://github.com/user-attachments/assets/e1d1c805-5565-4d7d-948f-b48daaec067f" />

**Simple Breakdown of This Menu:**

* **`Fields`:** `LS NABWV`: This line shows the exact columns currently visible on my (may be on your also) main screen (`L = Loss%`, `S = Sent`, `N = Newest/Last`, `A = Avg`, `B = Best`, `W = Worst`, `V = StDev`).
  
* **`Adding or Removing Columns`:** You can type the letter codes listed below (such as `D` for **Dropped Packets** or `J` for **Jitter**) to add new data columns, or use Backspace to remove the ones you do not need.

* **How to Save:** Once you type your desired field letters, simply press Enter to return to the main screen with your new custom table.

---

**Quick Guide to All mtr Columns (1-Line Meanings)**

* **`<sp>` (Space):** Adds an empty gap between columns to make the table easy to read.
 
* **`L` (Loss Ratio):** Shows the percentage (%) of data packets that got lost on the way.

* **`D` (Dropped Packets):** Shows the exact count of packets that failed to reach the destination.

* **`R` (Received Packets):** Shows the exact count of packets that came back safely.

* **`S` (Sent Packets):** Shows the total number of test packets sent out so far.

* **`N` (Newest RTT):** Shows the speed (in ms) of the very last packet sent.

* **`B` (Min/Best RTT):** Shows the fastest response time recorded during the test.

* **`A` (Average RTT):** Shows the average speed across all sent packets.

* **`W` (Max/Worst RTT):** Shows the slowest response time recorded during the test.

* **`V` (Standard Deviation):** Shows how steady the internet speed is (a lower number means a more stable connection).

* **`G` (Geometric Mean):** Another type of average speed calculation that ignores sudden extreme spikes.

* **`J` (Current Jitter):** Shows the live, sudden jump or delay change between two back-to-back packets.

* **`M` (Jitter Mean/Avg):** Shows the average jump/fluctuation in ping speed over time.

* **`X` (Worst Jitter):** Shows the biggest sudden spike or delay jump recorded during the test.

* **`I` (Interarrival Jitter):** Shows the exact gap difference in arrival times between packets (useful for checking video call or gaming lag).😁

---

**How to Edit `Fields:`** 

Press `O` top open order of fields, type your desired column letters (such as `LS J`), use the Spacebar to overwrite (delete) any extra old letters. It goes to the left while deleting letters. So, use it carefully. Press Enter to apply. When you will open the open order of fields, then the first letter will be blinking, now if you want to change every field then do SHIFT + <letter> directly on blinking first letter. Now if you want to add only 2-3 fields delete others one by pressing spacebar. If you want to add space between them like as after LS of LS NABWV field or like L S N A B W V, then, when you will start writing from the very first letter, give space after writing letters.

* **Quick Reset Tip:** If you accidentally type too many letters, simply press `Enter`, press `Q` to quit, and restart `mtr <wesite_name> again to get the default (previous) table back.
  
* **Spacing Tip:** You can either type all letters together (like LSXJVW) for a compact table, or press the Spacebar once between letters (like LS XJVW) to add a clean empty gap between columns.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c1b03b5e-de08-4e09-8b11-b174541859e8" />

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ff6f6483-5c64-4707-b35f-e0d195ecb95c" />

* I created `DJ NABWV` my new custom field set adding two new things like dropped packets and current jitter as compared to previous one `LS NABWV`. In this way, you can customize them as per your requirement.

---

**Important Command:**

* We can use `sudo mtr -n -r -c 6 -T -P 443 github.com` command to make a real world report.

**Scenario:** Suppose, you are working in a company you traced the hops with mtr command and then, saw that there is loss of packets. Whenever this thing happens, a proof report to the company and internet service provider is necessary to troubleshoot and check the internet router on which packets are losing. Now, you can create a proof file with the command and send it to them. You will send fake packets (data) to the server of your company's website and record in a table or a file by redirecting data using (>). It takes 5-10s generally to create the table for you.

**SYNTAX:**

* `sudo mtr -n -r -c <packets_number> -T -P <port> <website_name>`

**The flags:**

* -n - To see the ip of the server.

* -r - To make a report table.

* -c <packets_number> - To send packets to the server.

* -T - For TCP connections.

* -P - To describe port number.


**EXAMPLE:**

* `sudo mtr -n -r -c 6 -T -P 443 github.com`


```bash
sudo mtr -n -r -c 6 -T -P 443 github.com
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/371f9969-4a30-4068-81b9-a89c1a8d3273" />

* You can clearly see that it has created a table for us. There was packet loss issue there with me,so that's why there are o packet loss and good internet speed.😁 The `135.235.149.144` number is the ip of the one of the server's of github.


* Redirecting the report directly in a file.

**SYNTAX:**

* `sudo mtr -n -r -c <packet_number -T -P 443 <website_name> > <file_name>`

* Syntax is same btw, just add > sign and write file name at the last.

**EXAMPLE:**

* `sudo mtr -n -r -c 6 -T -P 443 github.com`

```bash
sudo mtr -n -r -c 6 -T -P 443 github.com
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/1764ab50-f65f-4a39-afc3-9a66ca796149" />

---

**Real-World Uses of `mtr`:**

In real-world IT and Cloud jobs, engineers use mtr whenever users complain about slow apps or unstable connections:

* **Finding Who is at Fault:** It clearly shows whether the connection drop is happening inside your own server or in the Internet Service Provider's (ISP) network.

* **Fixing Call & Gaming Lag:** By adding columns like Jitter (J) and Dropped (D), engineers can spot unstable internet lines that cause video calls to freeze.

* **Sending Proof to Internet Providers:** Engineers run mtr to collect live data and send the report as proof to the ISP to fix broken network routes.

---

# SYSTEM CONTROL COMMANDS (`REBOOT` & `SHUTDOWN`):

These commands are used to safely restart or power off a Linux system. They are crucial when managing headless remote servers or cloud environments where no physical buttons or graphical menus are available. 

**COMMANDS:**

* **`sudo reboot`** - This command is used to Restart the system immediately. When we have to apply updates or in the event that the terminal hangs.

```bash
sudo reboot
```

* As, i am not going to reboot or restart my own system, so i cannot provide an example. Use this when you needed.

---

* **`sudo shutdown now`** - This command shuts down the system completely and immediately. It is Used for turning off the server once work is finished.

```bash
sudo shutdown now
```
---

* **`sudo shutdown +5`** -	You can set a 5-minute timer before shutting down—useful when you’re waiting for a background task to finish. For instance, if a task is running in the background and you know it will be complete in 5 or more minutes, you can run a command so that the system shuts down after those 5 minutes.

**SYNTAX:**

* `sudo shutdown +<minutes>`

```bash
sudo shutdown +5
```

---

* **`sudo shutdown -c`** - It cancels a previously scheduled shutdown. If you have accidentally set a shutdown timer, you can use this command to turn it off.

```bash
sudo shutdown -c
```
---

# USER MANAGEMENT IN LINUX (USER CREATION):

Linux is a **multi-user system**, meaning multiple users can log in and interact with the **system** simultaneously. Managing users efficiently is critical for system **security** and access control.

**COMMANDS:**

* **`cut -d: -f1 /etc/passwd`** - It extracts only the **first column** (the **username**) from the `/etc/passwd` file and displays it as a simple list (e.g., `root`, `harsh`, etc.). All the users information is saved in the `/etc/passwd` file.

```bash
cut -d: -f1 /etc/passwd
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d0814b7e-eeec-4857-a097-ec0d6d4f7989" />

* You can see all the usernames of the system.

---

* **`sudo useradd`** - It easily creates a new user with a home folder and a password. Always use this method—it is the most secure and the best option.

**SYNTAX:**

* `sudo useradd <name>`

**EXAMPLE:**

* `sudo useradd alice`

```bash
sudo useradd alice
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/b33b14bd-abe8-40ce-b335-0de5dabbc549" />

---

<img width="400" alt="image" src="https://github.com/user-attachments/assets/85e950b0-a4a5-447d-804a-6eef9bd8bf37" />

* You can clearly see that the user I created with user name alice has been created successfully.

---

* **`sudo adduser`** - It creates only a basic user account. Useful when users need to be created within automation scripts without any interactive prompts.

**SYNTAX:**

* `sudo adduser -m <name>`

**EXAMPLE:**

* `sudo adduser -m sam`

```bash
sudo adduser -m sam
```

**EXPECTED OUTPUT:**


---

* **`sudo usermod -aG <name>`** - Used to add the newly created user to the sudo group, granting them administrative (root) privileges.

***SYNTAX:**

* `sudo usermod -aG sudo <name>`

**EXAMPLE:**

* `sudo usermod -aG alice`

```bash
sudo usermod -aG alice
```

**EXPECTED OUTPUT:**


---

* **`sudo deluser`** - It deletes an existing user from the system. Safely removes a user account from the system when it is no longer required.

**SYNTAX:**

* `sudo deluser <name>`

**EXAMPLE:**

* `sudo deluser alice`

```bash
sudo deluser alice
```

**EXPECTED OUTPUT:**


---

**IMPORTANT INFO:**

**THE LOW-LEVEL APPROACH:** USING THE `useradd` COMMAND:

While `adduser` is the recommended interactive script for beginners, Linux also provides a low-level, non-interactive binary command called `useradd`.

By default, running just `useradd <user_name>` is very raw, it will not create a **password**, nor will it create a **home directory** for the user in which he will create, modify and manage files etc. 

To make it **functional**, you must **manually pass** specific following flags:

**SYNTAX:**

* `sudo useradd -m -s /bin/bash <user_name>`

**EXAMPLE:**

* `sudo useradd -m -s /bin/bash alice`

```bash
sudo useradd -m -s /bin/bash alice
```

**EXAMPLE OUTPUT:**



---

**UNDERSTANDING THE FLAGS:**

* **`-m` (Create Home Directory):** Forces the system to automatically generate a dedicated home folder for the user at `/home/<user_name>`.

* **`-s /bin/bash` (Set Default Shell):** Explicitly (manually) defines **Bash** as the default command **shell** for the new user, ensuring they get a proper **terminal environment** when they log in.

---

**SETTING THE PASSWORD FOR `useradd`:**

Since `useradd` does not prompt you for a **password** automatically, you must manually set it right after creating the user by running the `passwd` command:

**COMMAND:**

* `sudo passwd <user_name>`

**EXAMPLE:**

* `sudo passwd alice`  (The system will then securely prompt you to type and confirm the new password).

---

**DIRECT COMPARISON: `adduser` vs `useradd`**

To keep it crystal clear for you, here is how they stack up against each other:

**Features `adduser`:**

**Command type** - High level interactive script.

**Home Directory (`/home`)** - Automatically creates without any flags.

**Password Prompt** - It prompts you to set a password instantly.

**Best Use Case** - When creating users manually in the terminal.

---

**Features `useradd`:**

**Command Type** - Low level raw binary (0,1) command. *Note: Binary is the language of computer. It's base is 2 and it uses 0 and 1 digits for working and understanding our inputs or prompts.*

**Home Directory (`/home`)** - Requires the `-m` flag to create it.

**Password Prompts** - Requires a separate sudo passwd command later.

**Best Use Case** - Perfect for automated DevOps / Bash scripts.

---

**MODIFYING EXISTING USERS: THE `usermod` COMMAND** **(other uses)**

The `usermod` command in Linux is used to modify a **user's account** settings after it has been created. Whether you need to change a `username`, update a **home directory**, or lock an account, `usermod` handles it easily.

* **Granting Admin Privileges (`-aG`):** Appends the user to a specific **supplementary group** without removing them from their current groups. This is primarily used to give a user **`sudo` (administrative)** access.

**COMMAND:**

* `sudo usermod -aG sudo username`

**Flags & Syntax:**

* **Changing Login Name (`-l`):** It Changes the **login name** of the user from **old to new**.

**SYNTAX:**

* `sudo usermod -l <new_username> <old_username>`

**EAXMPLE:**

* `sudo usermod -l elis alice`

**EAXMPLE OUTPUT:**


**Locking and Unlocking Accounts (`-L` / `-U`):** Temporarily **disables** or **re-enables** a user account for security purposes.

**SYNTAX:**

* `sudo usermod -L <username>` - To lock the account.

* `sudo usermod -U <username>` - to unlock the locked account.

**EXAMPLE:**

* `sudo usermod -L alice`

* `sudo usermod -U alice`

**EXAMPLE OUTPUTS: (for overview)**


# SCHEDULING ONE-TIME TASKS: THE `at` COMMAND

Think of the **`at`** command like an **alarm** on your **phone**. If you want to run a command or script **automatically** at a future date or time only once, Linux gives you the `at` command.

---

**COMMAND:**

* **`at` (One-Time Alarm):** Unlike **cron jobs** (which run repeatedly every day or week), an **`at` job** runs just once at your set time, finishes its work, and removes itself **permanently** from the list (`queue`).

---

**How It Works (The Interactive Prompt)**

When you run the `at` command with a time, your **terminal changes** into a special input box that looks like `at>`. Inside this box, you type the exact command you want **Linux** to run later, and then save it.

---

**SYNTAX:**

* `at <TIME> <DATE>`

* You can also write only **time** as well as only **date**, according to your requirement.

**EXAMPLE:**

* `at 2:05 5dec`

```bash
at 2:05 5dec
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/361cb8a6-590a-4ea5-ba93-8f822c9a6809" />

* You can see that it has successfully taken our command `at 2:05 5dec` and opened the `at>` prompt without any error.

---

**Easy Steps to Schedule a `Job`:**

**1**. **Set the Time:** Type the `at` command with your desired time (**for example:** `at 11:30` PM) and press `Enter`.

**2**. **Type Your Command:** The terminal screen will change to an `at>` prompt. Now, type the full path of your script or command (**for example:** `sh /home/harsh/scripts/backup.sh`) and press **Enter**.

**3**. **Save and Exit:** Press `Ctrl + D` on your keyboard to **save and exit**. Linux will confirm your alarm with a message like `job 1` at `Thu Oct 15 23:30:00 2026`.

---

**Flexible Time Formats (Natural English)**

The `at` command is very smart and understands simple **English time** words. Here are the best ways to set your time:

* **Specific Time Today:** `at 23:30` or `at 11:30 PM` (Runs at exactly `11:30 PM` today).
 
* **Specific Date & Time:** `at 2:00 PM 10/15/2026` or `at 14:00 15.10.2026` (Runs on **October 15th at 2:00 PM**).

* **After Few **Minutes/Hours** (Best for Testing):** `at now + 10 minutes` or `at now + 2 hours` (Runs 10 minutes or 2 hours from right now).

* **Using Simple Words:** `at midnight` (Runs at 12:00 AM tonight) or `at noon tomorrow` (Runs at 12:00 PM tomorrow).

---

**What to Type Inside the `at>` Prompt? (`Syntax` & `Path`)**

Once the `at>` prompt opens, you can type either a direct **Linux command** or the full path of a **script file**.

**1**. Running a Direct Command (Best for **Quick Testing**)

**SYNTAX:** 

* `<command> <full_file_path>`

**EXAMPLE:** 

* `touch /home/harsh/Desktop/test_done.txt`

(This will automatically create a file named test_done.txt on your Desktop at the set time).

```bash
touch /home/harsh/Desktop/test_done.txt
```

---

**EXPECTED OUTPUT:**

<img width="700" height="310" alt="image" src="https://github.com/user-attachments/assets/70eaccda-a670-4d38-9c49-d52f08b87c43" />

* You can clearly see that the file `test_done.txt` has been successfully **scheduled**. 

---

**2**. Running a Script File (**Real-World Use**)

**SYNTAX:**  

* `<tool_name> <full_path_to_script>`

**EXAMPLE:** 

* `bash /home/harsh/scripts/backup.sh`
or
* `python3 /home/harsh/app.py`

---

```bash
bash /home/<your_user_name>/scripts/backup.sh
```
```bash
python3 /home/<your_user_name>/app.py
```
---

**Important Rule:** Always Use the Full Path!

**Why Always Full Path?** Because `at` runs quietly in the **background**, it does not know which folder you are looking at. If you do not give the full path (**starting with `/home/...`**), you will not know where your file was created or saved.

**Quick Tip:** To find the exact full **path** of your current folder, just run the `pwd` command in your terminal.

---

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4ea4311e-08d2-42f6-aff6-9114745cc03e" />

* You can see that it has scheduled our script.

**NOTE:**

* You will learn all this better when you shall learn shell scripting. The above examples are only for normal practice.

---

**SCHEDULING A SCRIPT FILE (at + Scripts)** (**An overview**)

In real-world IT jobs, engineers use at to run script files (like **`.sh` Bash scripts** or **`.py` Python scripts**) that perform big tasks automatically, such as taking **server backups** or **cleaning old logs** at night.

---

**3 Important Rules (Requirements) for Scripts:**

**1**. **Always Give the Full Path:** Never type just `backup.sh`. Always write the complete path starting from `/home/...` (**example:** `/home/harsh/scripts/backup.sh`).

**2**. **Mention the Runner Tool:** Always write bash (or `sh`) before a **shell script**, and **python3** before a Python script so Linux knows how to run it. 

(**Tip:** If you already gave execute permission using `chmod +x`, you can type the path directly without `bash`).

**3**. **No User Input Prompts:** Since at runs quietly in the **background**, make sure your script does not pause to ask **"Are you sure? (Y/N)"** on the screen, or it will get stuck.

---

**Live Practice Example: Scheduling a Script with `at`**

Let's create a small sample script and schedule it to run automatically after **`1 minute`**:

**Step 1 (Create a Test Script):** Run **`echo 'echo "Backup done at $(date)" >> /home/harsh/backup_log.txt' > /home/harsh/backup.sh`** in your terminal.

**Step 2 (Schedule the Script):** Type **`at now + 1 minute`** and press **`Enter`**. Inside the **`at> prompt`**, type **`bash /home/harsh/backup.sh`**, press **`Enter`**, and press **`Ctrl + D`** to save.

**Step 3 (Verify the Result):** Wait for `1 minute`, then run **`cat /home/harsh/backup_log.txt`**. You will see the **success message with the exact date and time!**

---

**SYNTAX:**

* `echo 'echo "Backup done at $(date)" >> /home/<your_loggedin_name>/backup_log.txt' > /home/<your_loggedin_name>/backup.sh`

* `at now + <minute>`

* `bash /home/<your_loggedin_name>/backup.sh`

* `cat /home/<your_loggedin_name>/backup_log.txt`

---

**EXAMPLE:**

* `echo 'echo "Backup done at $(date)" >> /home/harsh/backup_log.txt' > /home/harsh/backup.sh`

* `at now + 1 minute`

* `bash /home/harsh/backup.sh`

* `cat /home/harsh/backup_log.txt`

---

```bash
echo 'echo "Backup done at $(date)" >> /home/harsh/backup_log.txt' > /home/harsh/backup.sh
```
```bash
at now + 1 minute
```
```bash
bash /home/harsh/backup.sh
```
```bash
cat /home/harsh/backup_log.txt
```

---

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/158ccfd0-9f77-4a44-a07c-d84265511242" />

---

**Step-by-Step Explanation of What Happened:**

**Creating the Script:** First, we created a small script file (`backup.sh`) that writes a **success message** along with the current date and time into `backup_log.txt`.

**Setting the Timer (at now + 1 minute):** Next, we told Linux to run this task `1 minute` later. Linux showed a standard note (**warning: commands will be executed using `/bin/sh`**) which is completely normal, and opened the `at>` prompt.

**Adding the Script & Saving (<EOT>):** Inside the `at>` prompt, I typed `bash /home/harsh/backup.sh` and pressed `Ctrl + D`. The `<EOT>` (**End of Transmission**) symbol means our **input** was saved, and Linux confirmed it as `job 3` scheduled for `05:34:00`.

**Checking the Result:** After waiting for `1 minute`, we ran `cat /home/harsh/backup_log.txt`. The message **Backup done at `Tue Nov 24 05:34:00 AM UTC 2026`** appeared on the screen, proving that Linux ran our script automatically right on time!

---

**Note on Job Numbers (`job 3`):** 

Linux gives a **unique serial number** to every `at` task. Even if **old jobs** are finished or deleted, the counter keeps moving forward (like `job 1`, `job 2`, `job 3`), which is completely normal.

---

**What did the script actually do?**

At the exact scheduled time (`05:34:00`), the script checked the **system clock**, automatically created a **new file** named `backup_log.txt`, and saved a time stamped confirmation message inside it.

**Note:** 

Since this is just a **practice demo**, the script did not perform a real **heavy backup**—it simply created a **log file** and wrote a confirmation message with the exact time to prove that the `at` scheduler worked!

---

**Verifying the Script & Log Files (`ls` & `cat`)**

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/4648ce5a-7afa-4ce8-b2d7-a4c1d6195158" />

---

**Checking the Files (`ls`):** Running `ls` shows that both files (`backup.sh` and `backup_log.txt`) are now present in our **home folder**. Note that `backup_log.txt` was created automatically by our **script** when the timer went off.

**Reading the Script (`cat backup.sh`):** This shows the exact **instruction** we gave to the `at` command to run:

`echo "Backup done at $(date)" >> /home/harsh/backup_log.txt`

**echo:** Prints the text message `"Backup done at..."`.

**$(date):** Automatically fetches the exact **live date and time** from the system clock at that moment.

**`>>` (Redirect):** This simply means **redirect**. Instead of printing the **`echo` message** on the terminal screen, we are telling Linux to redirect and print it directly **inside `backup_log.txt`**.

**Checking the Final Output (cat backup_log.txt):** Reading the **log file** reveals the saved message **Backup done at Tue Nov 24 05:34:00 AM UTC 2026** which we redirected to the system, proving that the `at` command ran our script right on schedule!

---

# Managing Scheduled Jobs (`atq` & `atrm`)

Once you set an **`at` job**, you can easily view or **cancel** it before it runs:

**COMMANDS:**

* **`atq` (At Queue):** Shows a list of all **pending jobs** waiting to run, along with their **Job ID** numbers.

```bash
atq
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d1efbd7f-d39f-4aa8-8e92-417a67619444" />

* My screen is **empty** because there are no **pending jobs** waiting in the queue right now.

---

**How will it look if there is a pending job?**

Since I had no **pending** jobs, I scheduled a sample task using the **`at`** command:
I scheduled a simple job that will automatically create a file named **`demo.txt`** after **10 minutes**. You can practice this too—just run the command below, type the task inside the `at>` prompt, and press **`Ctrl + D`** to save:

---

* **Step 1 (Set Timer):** `at now + 10 minutes`

* **Step 2 (Inside `at>` prompt):** `touch /home/<your_user_name>/demo.txt` *(then press `Ctrl + D`)*

---

```bash
at now + 10 minutes
```
```bash
touch /home/<your_user_name>/demo.txt
```

**EXAMPLE OUTPUT:**

<img width="400" alt="Screenshot 2026-12-01 132200" src="https://github.com/user-attachments/assets/3b9add47-cbb4-4a09-9f9c-d54f9e68bc32" />

* You can clearly see that the **job** has been scheduled **(`job 8`)**, and when I ran the `atq` command, it displayed my **pending** job in the queue.

---

* **`atrm` (At Remove):** Deletes a **scheduled job** if you change your mind or no longer need it.

**SYNTAX:**

* `atrm <Job_Id>`
or 
* `sudo atrm <Job_Id>`

---

**EXAMPLE:**

* `atrm 8`
or
* `sudo atrm 8`

---
 
```bash
atrm 8
```
```bash
sudo atrm 8
```

**NOTE:** If you are deleting a job that you created **yourself**, `sudo` is **not required**—you can simply run `atrm <Job_ID>`. You only need `sudo atrm <Job_ID>` when deleting a job created by **another user** or `root`.

---

**EXPECTED OUTPUT:**

<img width="400" alt="Screenshot 2026-12-01 132239" src="https://github.com/user-attachments/assets/e4821a8d-164d-4cd7-9c16-edc09c2cc0eb" />

* You can clearly see the **green active (running) status**, which proves that the `atd` service is up and running properly.

---

**Important Check: The `atd` Background Service**

For your `at` jobs to work, the background scheduler service (called **`atd`**) must be **running**. If your scheduled tasks are **not running** on time, use these commands:

* **To Check if it is running:** `sudo systemctl status atd`

```bash
sudo systemctl status atd
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/84ca1950-08d4-4832-9a70-6426b8edf3fb" />

---

* **Start the service (if stopped):** `sudo systemctl start atd`

```bash
sudo systemctl start atd
```

---

* **Auto-start on system boot (To enable it permanently):** `sudo systemctl enable atd`

```bash
sudo systemctl enable atd
```
---

**Troubleshooting: Avoiding the **`Garbled time`** Error**

**The Problem & Error:** 

<img width="400" alt="image" src="https://github.com/user-attachments/assets/66075d79-e00c-4e23-b889-6dd1af4d45c2" />

---

If you add **seconds** to your time (like `at 07:08:00`). Linux shows an error of **`Garbled time`** syntax error.

**The Reason:** The `at` command only reads **hours and minutes** (**HH:MM**). It does not understand **seconds**.

**The Easy Fix:** Never add **seconds** at the end. Always write `at 07:08` or `at 07:08 AM`. See the following image:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/912f5018-a038-4031-ad2b-f9b408cc8935" />

* You can clearly see that the command executed properly without any **errors** and opened the **`at>` prompt**. As I explained above, the **warning message** is completely normal when running this command.

---

# UNDERSTANDING OUTPUT REDIRECTION (`>` and `>>`)

Normally, when you run a **Linux** command, the output prints directly on your **terminal screen**. However, using **Output Redirection**, you can send that output straight into a **file** instead of showing it on the screen.

**1**. **The Overwrite Operator** (`>`)

**What it does:** A single greater than sign (`>`) sends the command **output** into a file. Use this, when you have to redirect the output of a command in a file for first time.

---

**Note:** If the file does not **exist** yet, Linux automatically creates it for you!

---

**Warning:** If the file already has **text** inside it, `>` will completely **delete** (overwrite) all the old text and replace it with the **new output**.

---

**SYNTAX:**

* `<Command_Name> > <File_Name>`

**EXAMPLE:** 

* `hostname > myinfo.txt`

```bash
hostname > myinfo.txt
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d485f72c-8cdf-420a-aa85-8500bdda9b3a" />

* My **hostname** is `Ubuntu`, and I redirected it into the `myinfo.txt` file. As mentioned above, Linux automatically creates the **file** for you even if it does not **exist** yet—`myinfo.txt` was not in my directory before, and `>` created it on its own.

---

**2**. **The Append Operator (`>>`)**

**What it does:** A double greater-than sign (`>>`) safely adds (appends) the **new output** to the very bottom of the file without **deleting** any **old text**. Use this when you have a file containing outputs already and when you have to add something new output to the file.

**SYNTAX:**

* `<Command_Name> >> <File_Name>`

**EXAMPLE:**

* `pwd >> myinfo.txt`

```bash
pwd >> myinfo.txt
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7b8b6c4e-b860-41f5-abdf-af30118d6ee8" />

* A **double greater-than** sign (`>>`) safely adds (appends) the new output to the very bottom of the file without deleting any **old text**. Use this when a file already has some **data** and you want to add **new output** below it.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/8fa1c1f4-f227-4d21-a80d-8475fad3db57" />

* Now you can clearly see the difference! Earlier, **`myinfo.txt`** had the outputs of both `hostname` and `pwd`. However, when I **redirected** the `ls` command using a single `>` sign, all my **previous data** got deleted (overwritten) and replaced with the **new output**.

---

## Real-World Use: Saving Environment Variables (`.env` File) using redirection signs

In real-world projects, developers use `>` and `>>` to quickly create and **update `.env`** (Environment Variables) files that store app settings like **database names**, **ports**, or **API** keys.

---

**What are `env` variables?**

Environment variables are like a **digital diary** that stores important system settings and rules (such as your `username`, `home folder` path, or where **system commands** are located). Whenever you run a **command**, Linux checks this diary (specifically the `PATH` variable) to find and run that command—otherwise, it throws a **command not found** error. You can view all your current environment variables using the **`printenv`** command.

```bash
printenv
```

---

**Very Important Rule (`echo` is Required):** Unlike normal commands (like `hostname` or `pwd` etc), you cannot redirect **variables** directly (for example, typing **`DB_HOST=localhost > .env`** will create an empty file!). You must always use echo first so Linux **prints** the text into the file.

---

**NOTE:** `echo` is used to **print** text on the **terminal**. When we want to print that text into a **file** instead, we use **redirection** signs—simple!`

---

**Step 1**. **(Create & Overwrite with `>`):** For example, Run `echo "DB_HOST=localhost" > .env` to create a **new `.env` file** and save the first setting inside it.

```bash
echo "DB_HOST=localhost" > .env
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/d6e94bd8-a463-4ab7-80eb-539b622098b4" />

* You can clearly see that it created the **`.env`** file and saved **`DB_HOST=localhost`** inside it.

---

**Step 2**. **(Add Safely with `>>`):** Now, as you have created a file named `.env` and redirected the `DB_HOST` in it. We shall use >> signs now. Run **`echo "DB_PORT=5432" >> .env`** to safely add the next setting at the bottom without **deleting `DB_HOST`**.

```bash
echo "DB_PORT=5432" >> .env
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2a70a550-8330-4396-b9ec-a3c3ac59428d" />

As you can see, it worked properly this time too. Both **`DB_HOST`** and **`DB_PORT`** are safely saved together.

---

**VERY IMPORTANT NOTE:**

* **`DB_HOST`** and **`DB_PORT`** are not existing system **environment variables** here, so `echo` did not fetch (print) any hidden value—it simply printed the exact **text line** I typed.
 
* This method is used when you want to **write** your own custom **configuration settings** (such as **`API` Keys**, **Database Hosts**, or `Ports`) directly as **plain lines** inside a `.env` file like this:

<img width="400" alt="image" src="https://github.com/user-attachments/assets/7e645db4-1df9-4492-bc14-1b1af16f37db" />

---

**What if we want to save the value of a real env variable in the file?**

If we want to get and save the **actual value** of an existing **environment variable**, we must use the **dollar (`$`)** sign along with `echo`. We have two easy options for this:

**1**. When we want to save it with a variable name (**`Key=Value`** format):

**SYNTAX:**

* `echo "<VARIABLE_NAME>=$<EXISTING_VARIABLE>" >> .env`

(**Note:** You can use any **filename** here, but since `.env` is the real-world standard, we are using `.env` for practice).

**EXAMPLE:**

* `echo "USER=$USER" >> .env`

```bash
echo "USER=$USER" >> .env
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/357ff024-9b70-4073-9299-df98d038750e" />

* You can clearly see that Linux got the **real value** of the **USER variable (harsh)** and saved it cleanly as `USER=harsh` inside the `.env` file.

**2**. When we want to save only the **value** (without a variable name):

**SYNTAX:**

* `echo "$<ENV_VARIABLE>" >> .env`

**EXAMPLE:**

* `echo "$USER" >> .env`

```bash
echo "$USER" >> .env
```

**EXAMPLE OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/985343c4-f525-4e1c-86e2-af526531230a" />

* As you can see, the value of the **`USER` environment variable (harsh)** has been saved successfully inside the file on its own, without any variable name.

**(Warning:** Never use a single `>` when adding **new lines** to an existing `.env` file, or it will **wipe out** (delete) all your saved settings as I told you above!)

---

# Understanding Input Redirection (`<`)

While `>` sends output out into a **file**, the less-than sign (`<`) feeds data into a **command** from a **file** instead of you typing it on the keyboard.

**SYNTAX:**

* `<Command_Name> < <File_Name>`

**EXAMPLE:** 

* `cat < my_file`

```bash
cat < my_file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/cbc4cd6e-0769-4bda-8e94-88bb179891fc" />

---

* We can also use the **`sort`** command with **input** redirection to arrange a file's data in alphabetical order **(A to Z)**.


**SYNTAX:**

* `sort < <file_name>`

**EXAMPLE:**

* `sort < file.txt`

```bash
sort < file.txt
```

**EXPECTED OUTPUT:**

* **The `file.txt` contains some **alphabets** that are in unordered form:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ca88bbb1-4f10-4603-8f2d-36c9092a2b4a" />

* **OUTPUT of `sort < file.txt` command:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/320ff264-8672-4f1d-89b9-b06c9355b40c" />

* I used **`sort < file.txt`** to arrange the letters alphabetically and show them on the screen using **input redirection (`<`)**. It sends the data from `file.txt` directly into the `sort` command, which then sorts the letters and prints them **cleanly** on the screen.

---

# Understanding Error Redirection (`2>` and `2>>`)

Normally, a single `>` only saves **successful outputs** into a file. If a command fails, the error message still prints on your **terminal** screen. To catch **error messages** and save them into a file instead, Linux uses `2>` and `2>>` (where `2` stands for **Error**).

**1**. **`2>` (Overwrite Errors):** Saves the error message into a **file**. If the file already has **old errors**, `2>` deletes them and writes only the **new error** as discussed before.

* So, let's practice these with **two scenarios:**

**Scenario 1:** Using it with a file that **exists**

**SYNTAX:**

* `ls <real_file_name> 2> <error_file_name>`
  
**EXAMPLE:**

* `ls my_file 2> errors.txt`

```bash
ls my_file 2> errors.txt
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/64af2b7e-aef7-46ea-b16c-0b55be30c385" />

* You can see that I ran this command on a **file** that actually exists in my **directory**. Because there was no error, it printed the file name **(my_file)** normally on my screen, and when I checked **errors.txt**, it was completely empty.

---

**Scenario 2:** Using it with a file that does **not exist**

**SYNTAX:**

* `ls <fake_file_name> 2> <error_file_name>`

**EXAMPLE:**

* `ls new_file 2> error.file`

```bash
ls new_file 2> error.file
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/9622b8aa-000a-4968-b717-abe5454a5408" />

* You can see that it did **not display** the file name on the **screen**. Instead, it quietly saved the error message inside **`error.file`** without showing it on the terminal.

**Note** **(Why did we use a `fake file` name above?)**

* In the example above, we used a `fake file` name **(`new_file`)** just to **force** an error and see how `2>` works. In real-world jobs, engineers always use **real file names**. But errors still happen unexpectedly when a file gets **accidentally deleted** by someone else, when you lack **"Permission denied"** access, or when the server **disk gets full** etc.

---

**2**. **`2>>` (Append Errors):** Safely adds the **new error** message at the bottom of the file without deleting any **old errors**.

**SYNTAX:**

* `ls <new_fake_file> 2>> <error_file_name>`

**EXAMPLE:** 

* `ls new_fake_file 2>> error.file`

```bash
ls new_fake_file 2>> error.file
```
 
**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/16c164df-c0b1-4c6a-838e-f762e4c30123" />

* You can see that it **redirected** the **new error** message safely into `error.file` without deleting the **previous** error message.

---

**What Happens When You Run `2>`? (Quick Review)**

* **If the File Exists (No Error):** The command works fine, the result **prints** normally on your screen, and `error.txt` file stays empty.

* **If the File Does NOT Exist (Error Happens):** The error does not show on your **screen**; instead, it gets saved inside **`error.txt`** (or any other error file that you created).

---

* **`2>/dev/null` (Hide Errors):** `/dev/null` is a **digital black hole** in Linux. Anything sent there **disappears** forever, which helps keep your screen clean from annoying **Permission denied** errors.

---

**When & Where to Use `2>/dev/null`? (Simple Examples)**

* You only need to use **`2>/dev/null`** when a command shows too many annoying **`Permission denied`** or **`No such file`** errors on your screen, and you want to hide them. While `2>/dev/null` is used with **several commands** professionally, here I will cover **only two** simple options.

---

Here are the 2 **easiest** examples to remember: **(Beginner Level)**

**1**. With **`find`** command (**Searching** for a File):

**SYNTAX:**

* `find / -name "<file_name>" 2>/dev/null`

**EXAMPLE:**

* `find / -name "file.txt" 2>/dev/null`

(When searching the whole computer, Linux shows many **Permission denied** errors for locked folders. Adding `2>/dev/null` hides all those **errors** and shows only your file).

```bash
find / -name "file.txt" 2>/dev/null
```

**EXPECTED OUTPUT:**

* **Error without `2>/dev/null`:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/299bffab-3187-48ed-8111-4f9cd5294efc" />

---

* **Solution with `2>/dev/null`:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/2cb34f69-3e0e-4b5b-9e94-40c5c08c482e" />

* You can see that it **removed** all the **errors** and cleanly showed the exact **path** of the file (`/home/harsh/file.txt`).

---

**2**. With **`ls`** command (**Checking** a Missing File):

**SYNTAX:**

* `ls <missing_file_name> 2>/dev/null`

(If the file does not exist, it simply hides the **error** message instead of printing red text on your screen).

**EXAMPLE:**

* `ls FILE 2>/dev/null`

```bash
ls FILE 2>/dev/null
```

**EXPECTED OUTPUT:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/c18b6d75-a3cd-4564-bf4d-5098d4740eb0" />

* You can see that the file named `FILE` was not in the directory (it was a **missing file**). So, it redirected the error **straight** into the `/dev/null` bin without printing anything on the **screen**.


**NOTE:**

* If you use this command with a **file** that actually **exists**, then Linux will print the file name normally on the **screen**, and no error will appear.

<img width="400" alt="image" src="https://github.com/user-attachments/assets/ebbe5a7f-5c67-4718-a871-873cd2741dc7" />

---

**Real-World Use (Why use `2>/dev/null` with `find` and `ls`?):**

* **With `find`:** When searching the whole **computer** for a file, Linux hits **hundreds** of locked folders and fills the screen with **`"Permission denied"`** errors—hiding your real answer. Adding `2>/dev/null` hides all those errors so you only see the **exact file path**.

* **With ls:** When you check **multiple folders** at once for a file. **For example**, you are looking for `notes.txt` file but do not know which folder it is in. You can run `ls Desktop/notes.txt Documents/notes.txt Downloads/notes.txt` to check for the file in all **three folders** (`Desktop`, `Documents`, `Downloads`). Linux shows **`"No such file"`** errors for the empty folders—making the screen **messy**. Adding `2>/dev/null` hides all those **missing-file** errors so you only see the **exact folder** where your file actually is.

---

**Why Redirect Errors Instead of Showing Them on Screen?**

When you are sitting in front of your **computer**, seeing errors on the screen is totally fine. However, in real-world IT jobs, we **redirect errors (`2>`)** for three main reasons:

**Nobody Watches at Night (Automation):** Automated scripts (like `at` or `cron` jobs) run late at **night** while you are sleeping. Saving errors to a file **(`2> error.log`)** lets you check what went wrong the **next morning**. So, all these **redirections** are used while writing **automation scripts**—whenever an error occurs, it goes directly into the error **file**, and the next morning you get to know how the **problem** happened.

**Separating Good and Bad Data:** When processing **big tasks**, engineers send successful results to the `success.txt` (`>`) file and failed tasks to the `failed.txt` (`2>`) file, making it super easy to fix only the **failed** items later.

**Hiding Thousands of Useless Errors:** When you search the entire **system**, Linux prints thousands of **Permission denied** lines that hide your real answer. Sending errors to the magic dustbin (**`2>/dev/null`**) keeps your screen clean so you only see useful **results**.

---

**Main Real-World Use of Redirections**

**Where are redirections used the most?** In real-world IT jobs, redirections (**`>`, `>>`, `2>`, `<`**) are mainly used inside automation scripts—such as **`cron` jobs** or **`at` scheduled tasks**—so that scripts can save **logs**, **read data**, and record **errors** automatically in the background without anyone sitting in front of the **screen**.

---

**Quick Summary of All 3 Redirections:**

* **`>` / `>>` (Output):** Sends normal results into a file.

* **`2>` / `2>>` (Error):** Sends **error messages** into a file (or hides them with `2>/dev/null`).

* **`<` (Input):** Feeds **file** data into a command and prints on the **screen**.

---

🎉 **You Did It! (Conclusion & What's Next)**

First of all, **huge respect** and **congratulations** to you for making it all the way to the end of this guide! Most people start learning Linux and **quit halfway**, but you stayed consistent, practiced the commands, and built a solid **real-world foundation**. You should be truly **proud of yourself!**

---

🚀 **What's Coming Next?**

This is just the beginning of your journey. Very soon, I will be releasing the next step-by-step practical guides covering:

* **In-Depth Linux Networking:** Mastering real-world **network troubleshooting** and **server connections**.

* **Shell Scripting & `cron` Automation:** Learning how to write **powerful `.sh` scripts** and automate daily tasks using `cron` jobs.

---

**Quick Tips for Your Journey Ahead:**

* **Practice Daily:** Do not just **read** the commands—open your **terminal** every day, **break things**, **fix errors**, and test everything **hands-on**.

* **Start Shell Scripting Next:** Now that you know how individual **commands** and **system work**, your next big step is **combining** them inside `.sh` script files to **automate** real tasks.

* **Build in Public:** Make your accounts on **`GitHub`** and **`LinkedIn`** and start sharing your journey, real world terminal **screenshots**, **daily learnings** on `LinkedIn` and `GitHub`—showing real proof of **work** opens amazing **doors in tech**.

---

🤝 **Stay Connected & Keep Learning**

If you enjoyed this guide, found it **easy** to understand, helpful and want to keep learning practical **`DevOps`**, **`Linux`** and **`cloud`** skills together:

* **Follow me on LinkedIn:** For daily **practical tips**, terminal screenshots, and **updates** on upcoming guides.

**Link:**

* Stay connected—let's grow, **build**, and master tech step by step!

Thank you so much for reading and **trusting** this guide. Keep practicing, Be curious, stop thinking start building, and see you in the next one! 💪🚀






