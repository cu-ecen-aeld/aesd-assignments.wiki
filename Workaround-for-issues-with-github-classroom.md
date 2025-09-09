# Overview

As of September 2025, a bug exists with github classroom which causes repository creation to fail in some instances.  See https://github.com/orgs/community/discussions/171982 for a related discussion.

You may notice when starting an assignment that the github classroom link used to create your assignment does not work as intended.

If this happens you may also go through the steps to create the repository yourself in your own namespace.

# Manual Repository Creation Steps

Follow the instructions in Github documentation [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) to create a new repository with the configuration outlined below.
1. For owner in step 4 you can select your own github name.
2. For name of the respository in step 3, for consistency it's suggested to use `assignmentX-<yourhandle>` where `X` is the assignment number and `<yourhandle>` is your github handle.  You can optionally prefix with `aesd` if desired.
  * You can use any name, however to align with other assignment instructions using something of this format is desired.
3. For repository visibility, ensure to choose "public".
  * This is especially important for the Coursera course as it will be the only way code reviewers will be able to access your repository.
4. Do not add any readme, gitignore or license.
  * These files will all be added when following assignment instructions.  Adding now will cause conflicts attempting to start the assignment.

An example of what your repository create page for assignment 1 should look like is shown below:
<img width="938" height="844" alt="image" src="https://github.com/user-attachments/assets/3c691fff-f982-404e-9d86-e969f0dcaac1" />

After creating, substitute any references to your assignment X repository in assignment documentation by using the one you've created yourself using these steps.

# Transfer of repository ownership to TAs/Professor
Once a new repository is created,the ownership should be transferred to one of the TA's or Professor. Below are the steps

1. In the personal repo created , click on `Settings` and scroll all the way to the end of the page and click on `Transfer`
<img width="821" height="712" alt="image" src="https://github.com/user-attachments/assets/684cd103-31f0-404f-b16d-be2b5f661b4f" />

2. Select `Specify an organization or username` and enter your TA/Professor's username and click `I understand, transfer this repository`
<img width="1032" height="645" alt="image" src="https://github.com/user-attachments/assets/2256770d-5570-44f6-8a6f-d8d5af16ae30" />

# For TAs to do : Transfer ownership to cu-ecen-aeld and update settings
1. The TAs/Professor will get an email from github as below click on to accept
<img width="912" height="305" alt="image" src="https://github.com/user-attachments/assets/3ce2ce16-f675-43fa-af39-2e3ddb37a438" />
2. After Step1 , the repository shall appear under your `Repositories` list 

<img width="1162" height="495" alt="image" src="https://github.com/user-attachments/assets/20ca3d0e-7f6c-4743-8a19-ff5f0aa8242f" />
3. In the repository's `Settings' again scroll down to the end of the page and click on `Transfer`. Once done , select `Select one of my organizations` and select `cu-ecen-aeld`. 
<img width="977" height="711" alt="image" src="https://github.com/user-attachments/assets/e3ce35ca-6b33-46fa-af56-788b12854aee" />

4. Once clicked on `I understand, transfer this repository`, a new page will appear as below in which select `Student Assistants..` and select `Transfer`
<img width="932" height="574" alt="image" src="https://github.com/user-attachments/assets/4f015109-fa69-46ef-abc7-b771d2087f9a" />

5. Once done go to the repository again under `cu-ecen-aeld` and click on `Collaborators and teams`. Once done, Modify the role of the author as `admin` and save.
<img width="1524" height="963" alt="image" src="https://github.com/user-attachments/assets/cd9e75e0-c349-49bb-ad1a-b482c13964f9" />



