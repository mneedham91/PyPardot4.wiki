The Prospect Accounts class queries and uses Pardot prospect accounts. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.prospectaccounts

**Methods**

_assign_ Assigns the prospect account to a user specified by user_id. ID the Pardot ID of the target prospect account.

_create_ Creates a new prospect account.

_describe_ Returns the field metadata for prospect accounts, explaining what fields are available, their types, whether they are required, and their options (for dropdowns, radio buttons, etc).

_query_ Returns the prospect accounts matching the specified criteria parameters.

_read_ Returns the data for the prospect account specified by id, the Pardot ID of the target prospect account.

_update_ Updates the data for the prospect account specified by id, the Pardot ID of the target prospect account.

