If you pull an update from this repository, run your site, and receive a message like this...

`There are pending model changes for ApplicationDbContext`

... then that means you need to update your database.

I don't commit migration code. This means you will have to generate your own with Entity Framework, which is a rather straight forward process as long as you haven't customized your database.

The way to do this is by creating a new migration just like in the setup documentation. Instead of using the name "initial" for your migration, you should use something new like the version number, or the date. Then update the database also the same way as the setup documentation.

If you've customized your database, just make sure you add code into the migration class which describes the customizations you've made. This can be complex so I won't go into it here too deeply. Either reach out to me at my email address or do some research on your own regarding modifying EF migration classes.