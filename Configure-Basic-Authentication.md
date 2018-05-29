To make use of basic authentication in MailSlurper you must first enable and configure it. In the **config.json** file there is a key named **authenticationScheme**. To enable basic authentication set the value of this key to `basic`. Once this is set there are four other settings that are required.

To secure user sessions a secret and salt are required. These are password you must setup that are used in encrypting user sessions and JWT tokens. Please note that these values are stored in plain text in you **config.json** file, and if you don't want to compromise your MailSlurper server, you should restrice access to this file to only administrative users on your system. The other required field is is the timeout for session. This value is set in minutes, and defaults to `120`, or 2 hours.

At this point your configuration file might look something like this.

```js
{
	"wwwAddress": "127.0.0.1",
	"wwwPort": 8080,
	"serviceAddress": "127.0.0.1",
	"servicePort": 8085,
	"smtpAddress": "127.0.0.1",
	"smtpPort": 2500,
	"dbEngine": "SQLite",
	"dbHost": "",
	"dbPort": 0,
	"dbDatabase": "./mailslurper.db",
	"dbUserName": "",
	"dbPassword": "",
	"maxWorkers": 1000,
	"keyFile": "",
	"certFile": "",
	"adminKeyFile": "",
	"adminCertFile": ""
	"authenticationScheme": "basic",
	"authSecret": "my_secret_change_me",
	"authSalt": "my_salt_change_me",
	"authTimeoutInMinutes": 120,
	"credentials": {}
}
```

The next step is to [create user credentials](Create-Basic-Auth-User-Credentials).