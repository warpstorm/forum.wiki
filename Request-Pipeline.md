First, check out [how the MVC Core request pipeline works](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.1). Then check out [how middleware works](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index?view=aspnetcore-2.1&tabs=aspnetcore2x).

We start in [Program.cs](https://github.com/jyarbro/forum/blob/master/Forum/Program.cs), where we define which Startup class to use, load all the appsettings files from the filesystem, and setup all the logging providers.

Next, in Startup.cs, we see the infrastructure for the application get loaded. The connection string for the database is pulled from your environment (i.e. Azure application settings), and then your appsettings file if none was found in the environment. Specific to this solution, in Startup.ConfigureServices(), there's a call to `services.AddForum()` which is an extension method found in [/Forum3/Extensions/ForumStartupExtensions.cs](https://github.com/jyarbro/forum/blob/master/Forum3/Extensions/ForumStartupExtensions.cs). You'll want to dig deeper into that file to trace the dependencies available.

Then, also in Startup.cs, we see `Startup.Configure()` where further configuration is finalized, and most importantly the routes are defined. Routes are how MVC knows where you send your traffic.

It's important to note for debugging purposes that the startup process does not run on every request. It's a bootstrapping process that configures the application, but the application will bypass the startup code for future requests.

Once your app has decided which route to use, the appropriate action method on your controller class will be called. You'll find these controllers in [this folder](https://github.com/jyarbro/forum/tree/master/Forum/Controllers).

Controllers will load dependencies through [constructor injection](https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/dependency-injection?view=aspnetcore-2.2). Depending on the complexity of the action, there will be calls out to repositories in [this folder](https://github.com/jyarbro/forum/tree/master/Forum/Repositories). The results of those calls will be passed back to the actions, and then the view models that are constructed by those actions will be passed to the `ForumViewResult` service located [here](https://github.com/jyarbro/forum/blob/master/Forum/Services/ForumViewResult.cs).

The `ForumViewResult` service will determine the final ViewData adjustments to make, and then call the view from the [Views](https://github.com/jyarbro/forum/tree/master/Forum/Views) folder.

The view provided to the user will have client side code which has been transpiled from [client app](https://github.com/jyarbro/forum/tree/master/Forum/client/app). Those client side functions are designed to connect a websocket using SignalR, and then based on commands sent through that websocket, certain additional XMLHttpRequests will be made to sideload content into the page depending on user actions.