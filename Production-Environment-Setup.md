This application is designed for Azure. This setup doc is not complete. If you cannot figure out a part of the setup, submit a GitHub issue here and I will update the docs with the details you need.

You will need to create 4 resources in Azure for this site to function.
1. An app service. This is the website.
2. A storage account.
3. SQL database.
4. A SendGrid account.

In the app service configuration page, open the Advanced Edit panel and paste the following:

    [
      {
        "name": "ASPNETCORE_ENVIRONMENT",
        "value": "Production",
        "slotSetting": false
      },
      {
        "name": "SendGridKey",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "SendGridUser",
        "value": "FILL THIS IN@azure.com",
        "slotSetting": false
      },
      {
        "name": "FromAddress",
        "value": "user@site.com",
        "slotSetting": false
      },
      {
        "name": "FromName",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "Imgur:ClientId",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "Recaptcha3SecretKey",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "Recaptcha3SiteKey",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "RecaptchaSecretKey",
        "value": "FILL THIS IN",
        "slotSetting": false
      },
      {
        "name": "RecaptchaSiteKey",
        "value": "FILL THIS IN",
        "slotSetting": false
      }
    ]

### Keys and Values

#### ASPNETCORE_ENVIRONMENT
This tells the application to disable some debug features and enable some user friendly error handling.

#### SendGridKey / SendGridUser
Get this from SendGrid after you setup your account.

#### FromAddress / FromName
SendGrid will tell your email receipients that your message is from this address / name. For example when they are resetting their password.

#### Imgur:ClientId
Register on imgur.com, then goto [the applications settings page](https://imgur.com/account/settings/apps) to register an app. Get the client ID from there.

#### RecaptchaSecretKey / RecaptchaSiteKey / Recaptcha3SecretKey / Recaptcha3SiteKey
Visit [the reCaptcha admin site](https://www.google.com/recaptcha/admin) and setup a v2 checkbox and a v3 account. The v3 will be used for most requests, and it will fail over to v2 when a user appears suspicious. This is used on the registration and login pages only.

# Deployment
Follow [this guide](https://docs.microsoft.com/en-us/azure/app-service/faq-deployment)