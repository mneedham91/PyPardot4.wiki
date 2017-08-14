The Emails class queries and uses Pardot emails. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.emails

**Methods**

_read_ Returns the data for the email specified by <email_id>. <email_id> is the Pardot ID of the target email.

_send_to_email_ Sends an email to the prospect identified by <prospect_email>

_send_to_id_ Sends an email to the prospect identified by <prospect_id>

_send_to_lists_ Sends an email to the lists identified by list_ids[]

_stats_ Returns the statistical data for the list email specified by <list_email_id>. <list_email_id> is the Pardot ID of the target email.