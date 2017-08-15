The Users class queries and uses Pardot users. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.users

**Methods**

_query_ Returns the users matching the specified criteria parameters.

_read_by_email_ Returns the data for the user specified by email, the email address of the target user.

_read_by_id_ Returns the data for the user specified by id, the Pardot ID of the target user.