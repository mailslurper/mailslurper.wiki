The following is a reference to the available RESTful API endpoints related to seed data and other general information. Once MailSlurper is running these endpoints are available for consumption. They require no authentication or any special protocols. All are called over HTTP on the address and port as configured in **config.json**. See [Server Configuration](Server-Configuration) for more details on configuring MailSlurper.

Endpoints
---------

### GET: /pruneoptions
This endpoint will retrieve prune options used to determine a date range for deleting emails.

#### Responses

**200 OK**

```js
[
	{
		"pruneCode": "60plus",
		"description": "Older than 60 days"
	},
	{
		"pruneCode": "30plus",
		"description": "Older than 30 days"
	},
	{
		"pruneCode": "2wksplus",
		"description": "Older than 2 weeks"
	},
	{
		"pruneCode": "all",
		"description": "All emails"
	}
]
```
