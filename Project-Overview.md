The following sections describe most components in the project directory

#### APIs
##### Twitter API: 
The Twitter API posts Tweets. The tweet can include an image or not. For more information about LinqToTwitter, the underlying library, [read these docs](https://github.com/yalmanzade/SMS-Marketing/wiki/Dependencies). Before you can use this library, you must apply for a developer account with Twitter. You will also need to apply for elevated permissions to post Tweets. This process will require you to provide more information about the app. You must have two-factor authentication turned on. Please check the [Twitter Developers](https://developer.twitter.com/) page to access more documentation.
##### Facebook API:
The Facebook API uses a user-supplied app ID and authentication token to authenticate the posting to Facebook pages. Ideally, there should be a login page where the user logs into Facebook and the necessary data is retrieved, however, fakebook is concerned with how their API is used and getting the permissions necessary is not possible without a business. The Facebook API is fully capable of posting but must be set up again every 60 days until it can be set up properly. Link to more Info about the Facebook sign-up process here when complete.
##### Twilio API: 
The Twilio API is responsible for sending text messages to customers that have been created (see customer controller). For the purposes of this application, you will need to purchase a phone number through the system administrator and add it to your account. Then, you will have access to sending texts to all customers that have been created for your organization. In order to send an image or video to your customers however, you will need to provide a working link in the link section of the post, when sms is enabled the link will then be used to send the video or image you wanted to send.

#### Controllers
##### Facebook Controller:
The Facebook Controller manipulates the Facebook data from the Facebook Table in the database. CD functions for the Facebook table are located here. As of this moment, it permanently removes the Facebook account from the database rather than disabling it. This enables the business to sync a new Facebook account to their organization if they are unable to access their old account.
##### Customer Controller:
The customer controller is used to create and disable customers from the customers Table in the database. The data is persistent, meaning a disabled customer still stays in the database. At the moment there is no way to re-activate the customer. Most views related to the customer are controlled here. The exception being the customer partial page used by the Organization controller. 
##### Twitter Controller
The Twitter controller will authenticate the users, and save the user credentials. It stores the credentials in a database table so the user does not have to authenticate every time they create a post. It can disable Twitter if the user decides to do so.
##### TwilioReceive:
TwilioReceive is responsible for signing up customers over SMS using Twilio. It also allows the user to unsubscribe from messages as well. This will create new customers in the customer model recording their name number and associated organization along with subscribe status. This should be under the API section but, webhooks were having problems locating the file when it was within that folder and this is the location it actually resides.

#### Models
##### AppUser:
The AppUser model is the identity object used to represent an app user. The same model is used for all users. You can update the model and properties to do more things. You can use migrations to apply the changes.
##### TwitterAuth: 
This model is used to store Twitter credentials for each organization.
##### FacebookAuth:
This model is used to store Facebook credentials for each organization. As of this moment, Facebook integration requires a developer account in order to function properly, as we couldn't get permission for 1 button authentication from Facebook.
##### Organization: 
The organization model is used to represent organizations. Some ViewModels are passed to the views to display more data. One example of this is the [Organization/Customers](https://github.com/yalmanzade/SMS-Marketing/blob/main/SMS-Marketing/Views/Organization/Customers.cshtml) view. This is the customer view model.
##### AppSettings:
This model represents key-value pairs that can be used to configure the application. This is an abstract implementation; therefore, the value pair can be anything you want. We have used it to store system variables such as tokens and application variables. It is recommended that your run StartUpData.sql before you run the application. However, not doing so will not break the app. The app will need the token information in order to post to social media and send SMS messages. The Facebook tokens are not needed as of now. However, we decided to include them in case they become a requirement. 

#### Services
##### Error Log:
This service will log any error message during execution into a file. The log file is located at /Logs/log.txt

