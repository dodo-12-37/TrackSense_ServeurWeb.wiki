On this page, you will find the procedure to host your server and your database online.

## Required Hardware

- A computer with Windows 10 or later
- Internet access
- An account on [SmarterASP.NET](https://www.smarterasp.net/)
- Visual Studio 2019 or later

## Hosting the Server

In this project, we host the server and database on https://www.smarterasp.net for the following primary reasons:

- 60 days of free trial
- Free SSL
- No credit card required
---
### Steps

1. Create an account on https://www.smarterasp.net. After logging in to the site, click the "Try now" button:
![Activation](./Documentation/images/1.activation.png)

2. You will be directed to the Hosting info page. After filling out the form, click "Next":
![Hostings info](./Documentation/images/2.hostingInfo.png)

3. Then click "Submit":
![Submit](./Documentation/images/3.soumettre.png)

4. You may need to wait 1 to 3 minutes for your hosting to be ready.
![Waiting](./Documentation/images/4.HosingStart.png)

5. When the hosting is ready, you will see the page below. Click the "Connection CP" button:
![Connection CP](./Documentation/images/5.ConnectionCP.png)

6. Now we need to get the website parameters that will be used for Visual Studio to publish the server to the hosting. Click the small arrow (step 1), then click the "Get Publish Setting" button:
![Get Publish Setting](./Documentation/images/6.GetPublishSetting.png)

7. Save this .Publish Settings file to your computer:
![Save Publish Setting](./Documentation/images/7.SavePublishSetting.png)

8. Because our website needs a database, SmarterASP.net offers two options: MySQL and SQL Server. In this project, we choose MySQL. Follow these steps:
![MySQL](./Documentation/images/8.MySQL.png)

9. Then click "Add Database":
![Add Database](./Documentation/images/9.AddDatabase.png)

10. Choose a database name and password, then click "Submit":
![Set name Database](./Documentation/images/10.setNameDatabase.png)

11. You will see the following page, which confirms that the database has been created successfully:
![Database created](./Documentation/images/11.DatabaseCreated.png)

12. Retrieve the connection strings by clicking the small button (button 1):
![Connection String](./Documentation/images/12.ConnectionString.png)

13. Make a note of the connection string and update the `connectionStrings` in the `appsettings.json` file in Visual Studio. Don't forget to replace **YOUR_DB_PASSWORD** with the password for the database you created in step 10.

14. Open your solution in Visual Studio and publish it using the "Import Profile" option, selecting the .publishSettings file you saved in step 7:
![Import Profile](./Documentation/images/14.ImportProfile.png)

15. You can now publish your server to the hosting.

16. Once you have installed the mobile application, you can update it with the URL of your server (procedure [here](https://github.com/dodo-12-37/TrackSense_AppMobile/wiki/User-Manual_en-US#edit-the-api-link)).

17. You can proceed to the next step [here](https://github.com/dodo-12-37/TrackSense/wiki/Home_en-US#4-mobile-application).
