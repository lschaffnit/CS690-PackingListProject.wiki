This document is about how to replicate the development environment for this project.

### SDKs and Tools
* [Install .NET SDK Version 8 from Microsoft](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks) 
* [Install Git from Git](https://git-scm.com/)
### Clone the repository on your local machine
* Run the following command in a terminal to clone the repository on your local machine:\
  `git clone https://github.com/lschaffnit/CS690-PackingListProject.git`
### Testing
* Move inside the solution folder:\
  `cd PackingListProject`
* Run the following test command:\
  `dotnet test`
* If all of the tests pass, you have successfully setup the development environment.
### Running the project
* Move inside the project directory:\
  `cd PackingListManager`
* Run the project:\
  `dotnet run`
### Contributing to the project
This repository is protected so you cannot commit directly to the main branch. Use the following steps to contribute to the project:
* Create a branch
* Write your code
* Test your code locally and make sure everything passes
* Commit and push your branch
* Create a pull request
### Making a release
* Do the following commands inside the solution directory:
  * `dotnet publish`
  * `zip -r PackingListManager.zip *` to create a zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes
