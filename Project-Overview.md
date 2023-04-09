The following sections describe most components in the project directory

#### APIs
##### Twitter API: 
The Twitter API posts Tweets. The tweet can include an image or not. For more information about LinqToTwitter, the underlying library, [read these docs](https://github.com/yalmanzade/SMS-Marketing/wiki/Dependencies). Before you can use this library, you must apply for a developer account with Twitter. You will also need to apply for elevated permissions to post Tweets. This process will require you to provide more information about the app. You must have two-factor authentication turned on. [Twitter Developers](https://developer.twitter.com/)
##### Facebook API: 
##### Twilio API: 

#### Controllers
##### Customer Controllers:
##### Twitter Controller
The Twitter controller will authenticate the users, and save the user credentials. It stores the credentials in a database table so the user does not have to authenticate every time they create a post. It can disable Twitter if the user decides to do so.

#### Models
##### AppUser:
The AppUser model is the identity object used to represent an app user. The same model is used for all users. You can update the model and properties to do more things. You can use migrations to apply the changes.
##### TwitterAuth: 
This model is used to store Twitter credentials for each organization.
##### FacebookAuth:
This model is used to store Facebook credentials for each organization. As of this moment, Facebook integration requires a developer account in order to function properly, as we couldn't get permission for 1 button authentication from Facebook.
##### Organization: 
The organization model is used to represent organizations. Some ViewModels are passed to the views to display more data. One example of this is the [Organization/Customers](https://github.com/yalmanzade/SMS-Marketing/blob/main/SMS-Marketing/Views/Organization/Customers.cshtml) view. This is the customer view model.

#### Services
##### Error Log:
This service will log any error message during execution into a file. The log file is located at /Logs/log.txt

