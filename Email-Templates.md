The Email Templates class queries and uses Pardot email templates. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.emailtemplates

**Methods**

_listOneToOne_ Returns a list of email templates which are enabled for use in one to one emails.

_read_ Returns the data for the email template specified by <id>. <id> is the Pardot ID of the target email template.