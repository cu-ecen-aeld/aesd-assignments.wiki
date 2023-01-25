Virtualbox is one option (in addition to a dedicated linux PC) for completion of coursework and assignments.  This page walks you through the setup of a VirtualBox Ubuntu instance.

# Steps to bring up VirtualBox with Ubuntu 20.04.2 
1. Download Oracle VirtualBox for your host PC. [Link](https://www.virtualbox.org/wiki/Downloads)
2. Download Ubuntu 20.04. Please be sure to use Ubuntu 20.04, Ubuntu 22.04 is not yet supported. Any subversion of Ubuntu 20.04 will work, provided it targets x64 targets.  ARM architecture hosts are not supported.  Prefer one with long term support(LTS). [Link](https://ubuntu.com/download/desktop)
3. Install VirtualBox as per steps indicated in its installer.
4. Create New machine in Virtual Box, name “Ubuntu 20
![name and os](https://user-images.githubusercontent.com/227565/175786513-743454c1-ef29-496e-9a10-f5f4cd1407d5.png)
5. Select RAM Size to at least 4 GB but not more than half of your total available RAM. It can be modified later also.
![memorysize](https://user-images.githubusercontent.com/227565/175786560-5a31555c-d1e7-4ea2-87ad-cb677c8dcf43.png)
6. Create a virtual hard disk and select VirtualBox disk image. Select dynamically allocated memory. Allocate at least 100 GB of space but ideally 200GB or more.  This is difficult to change later, and not all space will be used initially, so it's better to allocate larger if you can.
![createhdd](https://user-images.githubusercontent.com/227565/175786614-15cecf3e-75d4-46b1-80de-83b13477e27c.png)
![hdfiletype](https://user-images.githubusercontent.com/227565/175786639-9ab19a40-b46f-4299-a745-38ceea06a2b7.png)
![storageonhdd](https://user-images.githubusercontent.com/227565/175786617-ec536a43-cd16-43a1-83d6-c59312f68916.png)
cd47-4d21-b32b-e3165d979f9f.png)
![filelocationandsize](https://user-images.githubusercontent.com/227565/175786618-e6a3c880-5251-4398-88c1-03cce85aace0.png)
7. Select Ubuntu ISO file in optical drive.
![isoentry](https://user-images.githubusercontent.com/227565/175786686-15557550-085e-4cb4-88ba-2bba144fb6d5.png)
8. Start the machine and follow steps to create login and set date & time info. Restart of Virtual Machine is required after this.

