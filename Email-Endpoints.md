The following is a reference to the available RESTful API endpoints related to email. Once MailSlurper is running these endpoints are available for consumption. They require no authentication or any special protocols. All are called over HTTP on the address and port as configured in **config.json**. See [Server Configuration](Server-Configuration) for more details on configuring MailSlurper.

Endpoints
---------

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

### GET: /mail
Retrieves a collection of email items by page. This endpoint will return an object with the collection of emails, the total number of pages available, and the total number of records (emails) in storage. Each object in the email collection represents an email, as well as a list of any attachments. Note that attachment contents are *not* included in this response. Please see the **Attachment Endpoints** section for more information on how to retrieve the contents of an attachment.

A page/collection of emails consists of up to 50 email items.

#### Parameters
The email collection returned can be filtered by search criteria and a page number. These are basic URL parameters in the form of ```?parameter=value```. Note that all parameters are optional.

* **pageNumber** - Page of emails to retrieve. Optional. Defaut value is 1
* **message** - Filters emails where the subject and/or message body contains **message**. Optional
* **start** - Filters emails where the date sent is on or after **start**. Optional.
	* Format: *YYYY-MM-DD*
* **end** - Filters emails where the date sent is on or before **end**. Optional
	* Format: *YYYY-MM-DD*
* **from** - Filters emails where the sender contains **from**. Optional
* **to** - Filters emails where the recipient list contains **to**. Optional

#### Responses

**200 OK**

When an email is retrieved a 200 response is returned with a JSON body.

```js
{
  "mailItems": [
    {
      "id": "4233f8b3-af70-45ca-62eb-23dab81fd83f",
      "dateSent": "2016-03-12 01:11:22",
      "fromAddress": "<adam@adampresley.com>",
      "toAddresses": [
        "<test@altavista.com>"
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
    },
    {
      "id": "b34e6611-f6d5-4d8d-4267-6790166f4cf3",
      "dateSent": "2016-03-12 01:11:22",
      "fromAddress": "<fabio@yahoo.com>",
      "toAddresses": [
        "<adam@adampresley.com>"
      ],
      "subject": "HTML + Attachment Email",
      "xmailer": "MailSlurper!",
      "body": "<p>This is a <strong>HTML</strong> email with an attachment. It&#39;s got lots of &gt;great text&lt; &amp; special` characters.</p>",
      "contentType": "multipart/mixed",
      "boundary": "===============1528684440615522943==",
      "attachments": [
        {
          "id": "a5b36444-ead9-4da2-5ead-6fd6c1796fdd",
          "mailId": "b34e6611-f6d5-4d8d-4267-6790166f4cf3",
          "headers": {
            "contentType": "image/png",
            "mimeVersion": "",
            "contentTransferEncoding": "",
            "contentDisposition": "",
            "fileName": "MailSlurperLogo.png",
            "body": ""
          },
          "contents": ""
        },
        {
          "id": "d9e8cc89-d66e-4a38-5a2b-b972ab9f99a5",
          "mailId": "b34e6611-f6d5-4d8d-4267-6790166f4cf3",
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
 ],
  "totalPages": 1,
  "totalRecords": 2
}
```

**400 Bad Request**

If an invalid page number (ie. non-numeric) is provided a 400 Bad Request will be returned with a response of ```A valid page number is required```.

**500 Server Error**

If there is an error retrieving the email collection from the storage device a 500 Server Error will be returned with a message of ```Problem getting mail collection```. Additional information will be available in the console output where MailSlurper is running.

If there is an error getting the email count a 500 Server Error will be returned with a message of ```Error getting record count```. Additional information will be available in the console output where MailSlurper is running.

### GET: /mailcount
Returns the total number of emails captured by MailSlurper into storage.

#### Responses

**200 OK**

When an email is retrieved a 200 response is returned with a JSON body.

```js
{
  "mailCount": 100
}
```

**500 Server Error**

If there is an error retrieving the email count from the storage device a 500 Server Error will be returned with a message of ```Problem getting mail count```. Additional information will be available in the console output where MailSlurper is running.

### DELETE: /mail
Deletes emails from the storage device based on a criteria called a *Prune Code*. A prune code represents a date range for which to remove emails.

### Body
The body must contain a JSON data structure called a **DeleteMailRequest**. It looks like the following.

```js
{
  "pruneCode": "60plus"
}
```

Value prune code include the following.

* **60plus** - Any emails that are 60 days or older
* **30plus** - Any emails that are 30 days or older
* **2wksplus** - Any emails that are 2 weeks or older
* **all** - All emails

#### Responses

**200 OK**

When emails are successfully deleted a 200 response with a body of ```OK``` is returned.

**400 Bad Request**

If the JSON body passed into the request is invalid a 400 Bad Request will be returned. If the prune code passed in is invalid, a 400 Bad Request will be returned.

**500 Server Error**

If there is an error deleting emails from the storage device a 500 Server Error will be returned with a message of ```There was a problem deleting mails```. Additional information will be available in the console output where MailSlurper is running.

