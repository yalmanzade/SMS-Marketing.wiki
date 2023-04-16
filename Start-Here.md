# Welcome to the SMS-Marketing Wiki!

We have added important information about the project here. Hopefully, it helps.

## How to run the project.
1. Clone the project to your environment. If you use Visual Studio, it will download the packages and [dependencies](https://github.com/yalmanzade/SMS-Marketing/wiki/Dependencies) automatically. You might have to do that yourself if you decide to use a different IDE. If you clone the project from main, you will have to manually import the appsettings.json file and the Logs folder.

2. Add a connection string for your database. Our project uses an SQL database. Your database could be hosted locally or on the cloud.

3. Perform the initial migration. This will ensure you can run the program and log in.

4. Run StartUpData.sql using your database management environment. This will add the system variables needed to run the settings under the admin portal. For more information and implementation details, please check the SysAdmin controller. More details on the implementation are available [here](https://github.com/yalmanzade/SMS-Marketing/wiki/Project-Overview#appsettings).

You should be able to run the app at this point. You will need to create an account to be able to use the service. Also, you will need to set up an admin account. To do so, you can begin by creating a regular account. After that, set the appropriate flag to true. For more details please consult the [AppUser model](https://github.com/yalmanzade/SMS-Marketing/wiki/Project-Overview#appuser).