Virtualbox is one option (in addition to a dedicated linux PC) for completion of coursework and assignments.  This page walks you through the setup of a VirtualBox Ubuntu instance.

# Steps to bring up VirtualBox with Ubuntu 22.04
1. Download Oracle VirtualBox for your host PC. [Link](https://www.virtualbox.org/wiki/Downloads)
2. Download Ubuntu 22.04. Any subversion of Ubuntu 22.04 will work, provided it targets x64 targets.  ARM architecture hosts are not supported.  Prefer one with long term support(LTS). [Link](https://releases.ubuntu.com/22.04/).  A transition from 20.04 to 22.04 is in progress as of the Fall 2024 semester, so either 20.04 or 22.04 will be supported through 2024.
3. Install VirtualBox as per steps indicated in its installer.
4. Create New machine in Virtual Box, name “Ubuntu"
![image](https://github.com/cu-ecen-aeld/aesd-assignments/assets/112534481/762a81e1-f38c-4ee9-921e-9cf9d0ebcf53)
5. Setup Username and Password for the VM as preferred. 
![guest_additions](https://github.com/cu-ecen-aeld/aesd-assignments/assets/112534481/92cf1b21-3b48-4908-8f50-35ab463029ad)
6. Allocate at least 4 GB of RAM and 4 CPUs to your machine. More cores and RAM are generally better, however avoid assigning more than half of your total RAM/Cores to the VM to avoid performance issues.  Note that you can modify these values later.
![image](https://github.com/cu-ecen-aeld/aesd-assignments/assets/112534481/868c5cdb-20cd-4637-8b4e-97f5fdd2c4c7)
7. Create a virtual hard disk with at least 100 GB of space, ideally 200GB or more. 200GB or more is strongly recommended. Again, the higher the better.  This setting is difficult to modify later.
![pre_size](https://github.com/cu-ecen-aeld/aesd-assignments/assets/112534481/06bc0b73-f99f-4453-bad3-0084743212a3)
8. Verify that the settings that you have selected reflect on the summary page. 
![final](https://github.com/cu-ecen-aeld/aesd-assignments/assets/112534481/63c293aa-f7f4-44ae-935b-6f40f381ba5d)


# Steps to setup sudo on your VM 

Here's the summary of steps to be followed to setup `sudo` access on your VM. 
![image](https://user-images.githubusercontent.com/43494309/215220659-9cc26008-3c42-477e-a97a-1b0080bfa719.png)

Here's how you would go through the above steps: \
![image](https://user-images.githubusercontent.com/43494309/215220786-80ccc658-41da-4d94-8ab0-eb5cad9610a2.png)
![image](https://user-images.githubusercontent.com/43494309/215220829-b504b982-d525-4dc6-91f1-bb95c695e0b7.png) \
Sudo works after reboot \
![image](https://user-images.githubusercontent.com/43494309/215220913-cea907c3-fe5d-466f-b34e-07da82ebe4b3.png)
