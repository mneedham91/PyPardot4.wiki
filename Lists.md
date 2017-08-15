The Lists class queries and uses Pardot lists. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.lists

**Methods**

_query_ Returns the lists matching the specified criteria parameters.

_read_ Returns the data for the list specified by id, the Pardot ID of the target list.

_update_ Updates the provided data for the list specified by id, the Pardot ID of the list.

_create_ Creates a new list using the specified data.

_delete_ Deletes the list specified by id. Returns HTTP 204 No Content on success.