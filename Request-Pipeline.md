UNFINISHED.

First, check out [how the MVC Core request pipeline works](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/startup?view=aspnetcore-2.1).

In Startup.ConfigureServices(), there's [a call to services.AddForum()](https://github.com/jyarbro/forum/blob/78f2415728ca48ad2f5be37d805a249c80efd3cd/Forum3/Startup.cs#L86) which is an extension method found in [/Forum3/Extensions/ForumStartupExtensions.cs](https://github.com/jyarbro/forum/blob/master/Forum3/Extensions/ForumStartupExtensions.cs).