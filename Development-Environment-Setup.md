I use Visual Studio Enterprise on Windows 10. I have also successfully managed to get an older version of this app running in an Ubuntu Linux virtual machine before.

Install the [Azure SDK](https://azure.microsoft.com/en-us/downloads/) to ensure you have the Azure Storage Emulator.

Install any editor you want, but you'll need to make sure you can build .NET projects either through the IDE or from the command line. I suggest if you don't already have it, try [Visual Studio Community Edition](https://visualstudio.microsoft.com/vs/) for free.

You will need node.js installed in order for gulp to run the client side tasks such as compiling the TypeScript and styles. Visual Studio handles this for you, but users with other editors will need to do this manually.

## App Settings
Copy the appsettings.Development.json-example file to appsettings.Development.json. The connection strings should work as-is, but you can modify them if you want.

Change the imgur API string to enable automated imgur embedding when someone posts a link. Make sure you use a separate imgur app request for your localhost development because the URL will need to be changed due to cross-origin issues with reading the URL of the pop-up.

## Database setup

### If you're using Visual Studio
Open the Package Manager Console in Visual Studio.
Run the command `add-migration initial`.
Run the command `update-database`.

### If you're using some other editor

Install EF Core tools [following this guide](https://docs.microsoft.com/en-us/ef/core/miscellaneous/cli/dotnet).
Short version is to run `dotnet tool install --global dotnet-ef --version 3.0.0-*`.

Then read [this tutorial](https://www.entityframeworktutorial.net/efcore/cli-commands-for-ef-core-migration.aspx).

From the command line, navigate into the project folder. It's the one with the `Forum.csproj` file.
Run the command `dotnet ef migrations add initial`.
Run the command `dotnet ef database update`.

## Install process

When you first start the application, register your first user and then login. The board controller will notice there are no categories and then redirect you to `/Administration/Install`. This will execute some basic configuration of your site, including registering an admin role and placing your account in it.

When this is complete, simply click the banner image to return to the login page and login as an admin for the first time.