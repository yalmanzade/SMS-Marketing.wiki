We decided to deploy the project using Azure. You're welcome to use your preferred hosting services. Here are the instructions for deploying your project with Azure.

1. Create a free Azure Account on the [Azure Portal](portal.azure.com).

2. Start by deploying the database. Follow [these steps](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-sql-db-free-account-how-to-deploy?view=azuresql). Make sure you retrieve the connection string. You will need it for future steps. At this point, you can clone the program from the repository or open the project file contained within the ZIP folder. If you decide to clone the repository you will have to import the Logs folder and the appsettings.json file from the ZIP folder.

3. Add your IP address or IP ranges to the Azure Firewall. Also, run your first Migration using the Add-Migration command. Please note that there are two Data Contexes, therefore you must run two initial migrations. You can find these under program.cs. 

4. To deploy the app follow [these steps](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore?tabs=net60&pivots=development-environment-vs&source=docs). Below is the configuration we used. We decided to deploy from within Visual Studio but you can also deploy from GitHub.
![image](https://user-images.githubusercontent.com/37987445/232259974-9a502a52-eb50-487e-8289-e20cf6c7fa63.png)

4. Before you click publish, you should do the following: 
    * Copy your connection string(s) from step number two. Paste your connection string into the appsettings.json file.
    * Add the server's IP to the database server firewall.
    * Run StartUpData.sql against your database (Only do this if you have already done a migration).

5. After following these steps, you will get an URL where your app will live.