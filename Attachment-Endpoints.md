The following is a reference to the available RESTful API endpoints related to attachments. Once MailSlurper is running these endpoints are available for consumption. They require no authentication or any special protocols. All are called over HTTP on the address and port as configured in **config.json**. See [Server Configuration](Server-Configuration) for more details on configuring MailSlurper.

Endpoints
---------

### GET: /mail/{mailID}/attachment/{attachmentID}
This endpoint will retrieve an attachment from an email by the ID of the email and the attachment. This will then stream the attachment back to the caller. Note that attachments that are stored in Base64 encoding are first decoded, then streamed back.

#### Parameters
* **mailID** - ID of an email. An ID is a GUID generated and stored at the time MailSlurper captures the email
* **attachmentID** - ID of an attachment. An ID is a GUID generated and stored at the time MailSlurper captures the attachment

#### Responses

**200 OK**

The attachment data.

**400 Bad Request**

A 400 Bad Request will be returned if any parameters are missing or are unable to be retrieved.

**500 Server Error**

A 500 Server Error will be returned if there is a problem retrieving the attachment from the storage device, or if there is any issue decoding Base64 content.
