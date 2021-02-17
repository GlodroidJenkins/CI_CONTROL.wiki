# Continuous Integration In Glodroid Project
---
The main purpose of using Continuous Integration in the Glodroid project is to automate the processes of fetching and building AOSP for [the available build platforms](https://github.com/GloDroid/glodroid_manifest/tree/master#supported-devices). This page describes the usage of Continuous Integration mechanism using Jenkins integration system.

**Note:** It is important to note that there are a limited number of users that can run Glodroid Continuous Integration. So, please contact Glodroid Team for providing permissions for user.

# How To Run Continuous Integration
---
In order to triger a CI pipeline in Glodroid project follow the next steps below:

 **Step 1:** Create a new issue in the [CI_CONTROL](https://github.com/GlodroidJenkins/CI_CONTROL/issues) repository.

 **Step 2:** Specify the release version in the issue title.

 **Step 3:** Specify the [branch name or tag of release version](https://github.com/GloDroid/glodroid_manifest) and [the build platforms](https://github.com/GloDroid/glodroid_manifest/tree/master#supported-devices) to the issue description. 

 **Step 4:** Assign the "release" and "task" labels to the issue.

 **Step 5:** Press the "Submit new issue" button.
 
  **E.G.:** The issue fields and labels should be filled as follows:
 ![alt text](https://i.imgur.com/BlLwww5.png)

 **Note:** You must have permissions for assigning the labels to the issue. So, please contact the person responsible for  the permissions. 
 
 # Continuous Integration Flow in Glodroid Project
 ---
 There is a system utility **Cron** on the FTP server that is used to perform tasks at a specified time. In our case, we use Cron for running python script every minute. This script parses the issue for the assigned labels and, if the "release" and "task" labels have been found, the project fetching and building begins.
 
 There are several stages to get ready artifacts:
 1. After submiting the issue from user side, [GlodroidJenkins](https://github.com/GlodroidJenkins) assigns "starting" and "fetching" labels that indicates that preparing for the project fetching and building has been successfully completed. Obviously, it also shows that the project fetching has begun.
 2. After that, [GlodroidJenkins](https://github.com/GlodroidJenkins) switchs "building" label to "fetching" label that is a signal that fetching has been successfully completed and bulding stages has started.
 3. If the building has been successfully completed or failed, the artifacts would be saved on FTP. 
 Ready artifacts can be found in glodroid/builds directory. 
 4. After passing the above steps for all platforms in the issue comment,  [GlodroidJenkins](https://github.com/GlodroidJenkins) assigns the "done" label and it means that the issue can be closed. Otherwise, if the "fail" label has been assigned, please contact Glodroid Team.
 
**Note:** If after the project build stage, you do not see a comment that the artifacts have been saved on FTP, please contact the person responsible for administering of FTP.


# Configs for connecting to FTP
---
**Host** = ftp.globallogic.com.ua

**User** = GloDroid

**Pass** = *ask person responsible for administering of FTP*

**Port** = 2222

**Directory with artifacts(images/logs)** = glodroid/builds
 
 
 
 
 



 






