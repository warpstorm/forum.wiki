UNFINISHED.

First, check out [how the MVC Core request pipeline works](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.1).

Then check out [how middleware works](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/middleware/index?view=aspnetcore-2.1&tabs=aspnetcore2x).

In Startup.ConfigureServices(), there's [a call to services.AddForum()](https://github.com/jyarbro/forum/blob/78f2415728ca48ad2f5be37d805a249c80efd3cd/Forum3/Startup.cs#L86) which is an extension method found in [/Forum3/Extensions/ForumStartupExtensions.cs](https://github.com/jyarbro/forum/blob/master/Forum3/Extensions/ForumStartupExtensions.cs).

It's important to note that the startup process does not run on every request. It's a bootstrapping process that configures the application, but the application will bypass the startup code for future requests making breakpoints a pain to use outside of the middleware and controller phases of the request lifecycle.