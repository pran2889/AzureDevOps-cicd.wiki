Welcome to the AzureDevOps-cicd wiki!

Please find below steps to create CICD pipeline to deploy Gitlab Angular code to Azure app service using Azure DevOps.
1.Go to [DevOps Url](https://azure.microsoft.com/en-in/services/devops/)
***
2.Login with Azure credentials, Click on "Start free" button.
***
3.Click on "New Project" button.
***
4.Add Project name and visibility as private and click on create button.
***
5.Select project, You will able to see all devops options on left sidebar.
***
6.Mouse hover on "pipelines" menu and select "pipeline" option.
***
7.Click on "New Pipeline" Button., Select repository where your code exists (For demo purpose i am choosing other git for accessing Gitlab repository.
***
8. Click on "Add connection" button, Popup will be opened.
***
9.Enter git repository url (example : https://gitlab.com/projectname) and user name and password in respective text-boxes.
***
10. Once authenticated, select connection and click on continue button.
***
11.Click on "Agent Job 1", Change display name if you want, also if you have any existing Agent pool then select that (This is option step, not necessary to make any changes in Agent Job 1)
***
12.Click on "+" icon on "Agent job 1" to add new task under this job.
***
13.Search "node" in search bar, select "Node.js tool installer" and click on add. Select current task and change Version Spec value in textbox to whatever node version your application supports. I am currently using node 10 so my value will be "10.x"
Click "Save and Queue" button and select "save"
***
14.Search "npm" in search bar, select "npm" and click on add. Change display name to "Angular cli installation", Set "Custom" option in command dropdown, write "install -g @angular/cli" command in "Command and arguments" text-box
Click "Save and Queue" button and select "save"
***
15.Search "npm" in search bar, select "npm" and click on add. Change display name to "Package installation", Set "install" option in command dropdown
Click "Save and Queue" button and select "save"
***
16.Search "Angular CLI" in search bar, For first time you need to install "Angular cli" package to your current azure deops project, Click on install, select project and install.
Now add same "Angular CLI", Set "build" option in command dropdown.
Click "Save and Queue" button and select "save"
***
