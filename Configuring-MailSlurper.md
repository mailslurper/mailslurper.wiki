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
		* The mail server setting in the ColdFusion adminstrator
		* SMTP connection information in a .NET ```Web.config``` file
		* SMTP connection information in your ```php.ini``` file
*