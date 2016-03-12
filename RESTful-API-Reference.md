The following is a reference to the available RESTful API endpoints. Once MailSlurper is running these endpoints are available for consumption. They require no authentication or any special protocols. All are called over HTTP on the address and port as configured in **config.json**. See [Server Configuration](Server-Configuration) for more details on configuring MailSlurper.

Email Endpoints
---------------

### GET: /mail/{mailID}
Retrieves a single email item by ID. This endpoint will return an object representing this email, as well as a list of any attachments. Note that attachment contents are *not* included in this response. Please see the **Attachment Endpoints** section for more information on how to retrieve the contents of an attachment.

#### Parameters
* **mailID** - ID of an email. An ID is a GUID generated and stored at the time MailSlurper captures the email

#### Responses

**200 OK**

When an email is retrieved a 200 response is returned with a JSON body.

```js
{
	"mailItem": {
		"id": "4233f8b3-af70-45ca-62eb-23dab81fd83f",
		"dateSent": "2016-03-12 01:11:22",
		"fromAddress": "\u003cadam@adampresley.com\u003e",
		"toAddresses": [
			"\u003ctest@altavista.com\u003e"
		],
		"subject": "Text + Attachment Email",
		"xmailer": "MailSlurper!",
		"body": "Plain text email with an attachment.",
		"contentType": "multipart/mixed",
		"boundary": "===============9188490277873914950==",
		"attachments": [
			{
				"id": "b3ccb0d8-a0ea-4944-6d2c-edd0fb73bb5e",
				"mailId": "4233f8b3-af70-45ca-62eb-23dab81fd83f",
				"headers": {
					"contentType": "image/png",
					"mimeVersion": "",
					"contentTransferEncoding": "",
					"contentDisposition": "",
					"fileName": "MailSlurperLogo.png",
					"body": ""
				},
				"contents": ""
			}
		]
	}
}
```

**400 Bad Request**

If there is a problem reading the ID from the URL a 400 Bad Request will be returned with a message of ```A valid mail ID is required```.

**500 Server Error**

If there is an error retrieving the email from the storage device a 500 Server Error will be returned with a message of ```Problem getting mail item```. Additional information will be available in the console output where MailSlurper is running.
