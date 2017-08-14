The Custom Fields class queries and uses Pardot custom fields. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.customfields

**Methods**

_create_ Creates a new custom field using the specified data

_delete_ Deletes the custom field specified by <id>. Returns HTTP 204 No Content on success.

_query_ Returns the custom fields matching the specified criteria parameters

_read_ Returns the data for the custom field specified by <id>. <id> is the Pardot ID of the target custom field.

_update_ Updates the provided data for the custom field specified by <id>. <id> is the Pardot ID of the custom field.

