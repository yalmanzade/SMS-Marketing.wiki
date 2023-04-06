Below is a list of dependencies that the SMS-Service requires to execute properly.

***

* [LinqToTwitter](https://www.linqtotwitter.com/): We use this library to interact with Twitter. Implementation details can be found under [Controllers/TwitterController](https://github.com/yalmanzade/SMS-Marketing/blob/main/SMS-Marketing/Controllers/TwitterController.cs). The library handles authentication, stores the credentials using a cookie. The library allows performing raw queries which means we can retrieve or post tweets. For more details, please read the [official documentation](https://www.linqtotwitter.com/). 

* [Identity Framework](https://learn.microsoft.com/en-us/aspnet/identity/overview/getting-started/introduction-to-aspnet-identity): We use entity framework to authenticate users. We modified the default user model. We use the AppUser model as our identity object. We decided not to use Identity Roles for simplicity's sake. However, you're encouraged to do so. Currently, we authorize users using their properties in the AppUser model.