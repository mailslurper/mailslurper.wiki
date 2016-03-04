MailSlurper supports the ability to filter the email list view so you can find the emails you are looking for. This is particularly useful if you are testing a high volume of test email and you wish to find that *one* special mail you've been working on all day!

To start searching for email click on the **Search** action button.

![Close-up of Header](images/closeup-header.png)

This will display a dialog that looks like this.

![Close-up of Email Search](images/closeup-search-email.png)

The Interface
-------------
There three primary sections in the search interface. The first is the search criteria, where you specify how to filter the email list view. The second is the **Saved Searches** button, which will present a dialog to select a previously saved set of search criteria. The third is the action buttons at the bottom of this dialog.

### Action Buttons
At the bottom of the dialog are the action buttons. Most of these are self-explanatory. The **Search** button will perform a search and filter the email list view. The **Cancel** button will close this dialog. The **Clear** button will clear out any search criteria from the dialog. The **Save** button is used to save a snapshot of your search criteria. Please note that pressing the **Clear** button simply clears the search criteria in the dialog. You must press the **Search** button to apply this search and display all emails.

### Search Criteria
Search criteria determine how you will filter the email list view. If you only want to see emails that have a subject of **bob** you would type ```bob``` into the **Subject or Message** box and press the **Search** button. This would filter the email list view and show any emails that have a subject or message that contains the word ```bob```. Here are the things you can filter.

* **Subject or Message** - Includes emails whose subject or message body contains your search criteria
* **From** - Includes emails whose sender email address contain your search criteria
* **To** - Includes emails whose recipient email addresses contain your search criteria
* **Date Range** - Includes emails whose date sent is within your date range criteria

Please note that the search criteria is done by combining all of these items together. So, for example, if you enter ```bob``` into the **Subject or Message** box, and ```jane``` into the **To** box, MailSlurper will only display emails that meet ***both*** criteria.

When searching it can be helpful to narrow your criteria by a date range. The date range selector allows you to do just that.

![Close-up of Email Search Date Selector](images/closeup-email-search-date-selector.png)

The date range selector provides some preset ranges for convience. It also allows you to specify a custom range. Please note that you cannot select any more than a two month timespan.

Saved Searches
--------------
Saved searches are search criteria that you have named and saved for future use. This is done by entering the search criteria you desire, then pressing the **Save** button. Doing this will present a dialog where you must type in the name of this search.

![Close-up of the Save Search Dialog](images/closeup-save-search.png)

Once a search is saved you can use it again by pressing the **Saved Searches** button. This will display a dialog with a drop-down box of all of your saved searches. Select the name of the saved search you wish to use and press the **OK** button. This will populate the search criteria boxes, and then you must press the **Search** button to execute the search.

![Close-up of Saved Search Selector](images/closeup-saved-search-selector.png)

It is important to note that saving a search ***does not*** save the date range.

Up next:
--------
[Managing Saved Searches](Managing-Saved-Searches)
