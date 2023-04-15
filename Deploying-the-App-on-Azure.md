We decided to deploy the project using Azure. You're welcome to use your preferred hosting services. Here are the instructions for deploying your project with Azure.

1. Create a free Azure Account on the [Azure Portal] (portal.azure.com).
2. Start by deploying the database. Follow [these steps](https://learn.microsoft.com/en-us/azure/azure-sql/database/free-sql-db-free-account-how-to-deploy?view=azuresql). Make sure you retrieve the connection string. You will need it for future steps.
3. Add your IP address or IP ranges to the Azure Firewall.
To deploy the app follow [these steps](https://learn.microsoft.com/en-us/azure/app-service/quickstart-dotnetcore?tabs=net60&pivots=development-environment-vs&source=docs).
4. After following these steps, you will get an URL where your app will live.