### Development Environment

I use Visual Studio Enterprise on a Windows 10 machine with Azure Storage Emulator running in the background. As this is an ASP.NET Core project, I have also successfully managed to get this running in an Ubuntu Linux virtual machine before.

### App Settings
Copy the appsettings.Development.json-example file to appsettings.Development.json, and setup connection strings as you see fit for your development environment.

### Database setup

You will need to run the `add-migration initial` command from the package manager console in Visual Studio. The name of the migration is actually entirely up to you. Alternatively, you could learn how to run the entity framework tools using the dotnet command line and add a migration that way if you don't own Visual Studio.

After you have added the first migration, you will then need to run the `update-database` command. This will create the database using the connection string in your appsettings.

### Setup Controller

By default, when you register your first user and then login, the board controller will notice there are no categories and then redirect you to `/setup/initialize`. This will execute some basic configuration of your site, including registering an admin role and placing your account in it.