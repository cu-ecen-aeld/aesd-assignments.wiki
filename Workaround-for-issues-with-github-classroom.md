# Overview

As of September 2025, a bug exists with github classroom which causes repository creation to fail in some instances.  See https://github.com/orgs/community/discussions/171982 for a related discussion.

You may notice when starting an assignment that the github classroom link used to create your assignment does not work as intended.

If this happens you may also go through the steps to create the repository yourself in your own namespace.

# Workaround

Try the workaround at [https://github.com/orgs/community/discussions/171982?sort=new#discussioncomment-15610318](https://github.com/orgs/community/discussions/171982?sort=new#discussioncomment-15610318) first as this typically will resolve the problem.

* Make sure you are signed in to github
* Navigate to this page: https://github.com/settings/organizations
* Accept the assignment from the organizations page


# Manual Repository Creation Steps

If the workaround above does not resolve the issue, follow the instructions in Github documentation [here](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-new-repository) to create a new repository with the configuration outlined below.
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

