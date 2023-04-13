Below is a list of dependencies that the SMS-Service requires to execute appropriately.

***

* [LinqToTwitter](https://www.linqtotwitter.com/): We use this library to interact with Twitter. Implementation details are under [Controllers/TwitterController](https://github.com/yalmanzade/SMS-Marketing/blob/main/SMS-Marketing/Controllers/TwitterController.cs). The library handles authentication, and stores the credentials using a cookie. The library allows performing raw queries to retrieve or post tweets. For more details, please read the [official documentation](https://www.linqtotwitter.com/). 

* [Entity Framework](): We use Entity Framework to scaffold the views, generate the database tables and update the database.

* [Identity Framework](https://learn.microsoft.com/en-us/aspnet/identity/overview/getting-started/introduction-to-aspnet-identity): We use Identity framework to authenticate users. We modified the default user model. We use the AppUser model as our identity object. We decided not to use Identity Roles for simplicity's sake. However, I would encourage you to do so. We authorize users by using properties in the AppUser model.

* [Twilio](): There are three NuGet packages we use that assist with using Twilio to send messages, for more information you can read each of their documentations. The first one is just known as [Twilio](https://www.twilio.com/docs/libraries/csharp-dotnet) and is the rest API helper library, the next package is [Twilio.AspNet.Core](https://www.nuget.org/packages/Twilio.AspNet.Core/8.0.0#show-readme-container), and the final package is [Twilio.AspNet.Common](https://www.nuget.org/packages/Twilio.AspNet.Common/8.0.0#show-readme-container).