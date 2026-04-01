### SDKs & Tools
* Install .NET SDK Version 10 from the official page [.NET SDK](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) or through packages in your linux distro
* Install Git from the official page Git [GIT](https://git-scm.com/) or through packages in your linux distro

### Clone the repository in your local
* Run the following command to clone it in your local
    *  git clone https://github.com/sabrinalkw/CS690-Project

### Testing
* CD into the solution folder
    * `cd CS690Project`
* Run the test command
    * `dotnet test` 
    * If you can see the tests passing, you successfully have the development environment.

### Running
* Go inside the project directory
    * `cd CS690Project` CD into solution
    * `cd Project` CD into project
    * `dotnet run`

### Development
The repository is protected so you can not directly commit to the main branch. Please follow the steps to contribute to the project:
* Create a branch
* Do your changes
* Test locally and make sure they pass
* Commit/push your branch
* Create a pull request

### Making a release
* Inside the solution directory
    * `dotnet publish`
    * Copy/paste `categories.txt`, `labels.txt` and `users.txt` file to the publish folder noted in the output of the command
    * `zip -r CS690Project.zip *` to create the zip file of the executables
* Create a new release in GitHub with the appropriate version number and notes
