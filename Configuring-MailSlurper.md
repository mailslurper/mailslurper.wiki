There are two facets to configuring MailSlurper. The first is the server configuration file, **config.json**, and the second is your user configuration, which controls how the MailSlurper interface behaves.

Server Configuration
--------------------
For MailSlurper to run correctly it must be configured. In the [Getting Started](Getting-Started) section we walked you through a basic setup. This section here will detail the configuration options of **config.json**. First let's see that configuration file again.

```js
{
	"wwwAddress": "127.0.0.1",
	"wwwPort": 8080,
	"serviceAddress": "127.0.0.1",
	"servicePort": 8888,
	"smtpAddress": "127.0.0.1",
	"smtpPort": 25,
	"dbEngine": "SQLite",
	"dbHost": "",
	"dbPort": 0,
	"dbDatabase": "./mailslurper.db",
	"dbUserName": "",
	"dbPassword": "",
	"maxWorkers": 1000
}
```

Let's get a breakdown of what each line is for.

* **wwwAddress** and **wwwPort** - This is the address and port to bind the user interface to. This is the address you will put in your browser to use MailSlurper
* **serviceAddress** and **servicePort** - MailSlurper runs an HTTP service that does things like get emails from your database, delete them, etc... This needs an address and port to run on.
* **smtpAddress** and **smtpPort** - This is the address and port to run the mail server on. The port for the average mail server is usually port 25.
	* For most Linux and Mac OSX systems, port 25 is restricted, and you must run MailSlurper as an administrator to bind to port 25
	* This address and port is what you would use for a mail server setting in your application, or application server. For example:
		* The mail server setting in the ColdFusion administrator
		* SMTP connection information in a .NET ```Web.config``` file
		* SMTP connection information in your ```php.ini``` file
* **dbEngine** - Specifies the database engine used to store captured emails. Options are: SQLite, MySQL, MSSQL
* **dbHost** and **dbPort** - Address and port to your SQL server. This is not used for SQLite
	* Microsoft SQL Server (MSSQL) runs on port 1433 in a default installation
	* MySQL runs on port 3306 in a default installation
* **dbDatabase** - Name of the database where emails will be stored. Recommend using ```mailslurper```
	* For SQLite this should be a path and file name. The default is ```./mailslurper.db``` which is a database file in the same directory where MailSlurper lives
* **dbUserName** and **dbPassword** - Credentials used to access your SQL server. This is not used for SQLite
* **maxWorkers** - Defines the maximum number of email processors. **1000** is usually plenty for most setups. For really high volume, on a server with plenty of resources (read RAM), you can set this higher
	* A single worker processes a single incoming email

By default the **config.json** file comes ready to run locally using SQLite, which is quite sufficient for simple usage. See [Using a SQL Server](Using-A-SQL-Server) for more information on how to setup and use a SQL server.

User Configuration
------------------
MailSlurper allows some basic user configuration to customize your slurping experience. It also provides a way to clean house a little by removing old emails.

![Admin Screenshot](images/admin-screenshot.png)

### Settings
The settings card displays options that customize your MailSlurper UI experience. These settings are stored in your browser's local storage, so they are user, machine, and browser specific. There are two settings available.

* **Date Format** - How to display dates
	* *US* - Dates are formatted like MM/DD/YYYY
	* *International* - Dates are formatted like YYYY-MM-DD
* **Auto Refresh** - Determines rate of how frequently to automatically refresh the email list view
	* *Don't auto refresh* - Turns off auto refresh. This is the default
	* *Every 5 minutes* - Refreshes the email list view every 5 minutes
	* *Every 10 minutes* - Refreshes the email list view every 10 minutes

### Prune Emails
Every now and again you may need to clean house. This card allows you to remove emails that are older than a threshold. To use this select the threshold from the drop-down box and click the **Remove** button. This will prompt you asking if you are sure.

![Prune Prompt](images/prune-confirmation.png)
