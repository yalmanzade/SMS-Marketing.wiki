The following sections describe most components in the project directory

#### APIs
##### Twitter API: 
The Twitter API authenticates the user and allows the app to post tweets. The tweet can include an image or not. For more information about LinqToTwitter, the underlying library, [read these docs](https://github.com/yalmanzade/SMS-Marketing/wiki/Dependencies).
##### Facebook API: 
##### Twilio API: 
#### Controllers:
##### Customer Controller:
The customer controller is used to create and disable customers. The Customer Controller works with the customer model.
##### Facebook Controller:
The Facebook Controller is used to link Facebook accounts. This creates a new instance of a FacebookAuth Model. Only one Facebook account can be linked at a time; should a company wish to use a new Facebook Account they will have to disable the current linked account. Doing so removes the associated FacebookAuth information from the database.
##### Twitter Controller

#### Models
##### AppUser:
The AppUser model is the identity object used to represent an app user. The same model is used for all users. You can update the model and properties to do more things. You can use migrations to apply the changes.
##### TwitterAuth: 
This model is used to store Twitter credentials for each organization.
##### Organization: 
The organization model is used to represent organizations. There are some ViewModels that are passed to the views to display more data. One example of this is the [Organization/Customers](https://github.com/yalmanzade/SMS-Marketing/blob/main/SMS-Marketing/Views/Organization/Customers.cshtml) view. This is the customer view model.
#### Services
##### Error Log:
This service will log any error message during execution into a file. The log file is located at /Logs/log.txt

