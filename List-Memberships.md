The List Memberships class queries and uses Pardot list memberships. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.listmemberships

**Methods**

_create_ Creates a new list membership using the specified data. list_id is the Pardot list ID of the target list and prospect_id is the Pardot prospect ID of the target prospect. Opting out prospect from list may also be added with this request.

_delete_ Deletes the list membership specified by list_id and prospect_id. list_id is the Pardot list ID of the list and prospect_id is the Pardot prospect ID of the prospect for the target list membership. Returns HTTP 204 No Content on success.

_delete_by_id_ Deletes the list membership specified by id, the Pardot ID of the target list membership. Returns HTTP 204 No Content on success.

_query_ Returns the list memberships matching the specified criteria parameters.

_read_ Returns the data for the list membership specified by list_id and prospect_id. list_id is the Pardot list ID of the list and prospect_id is the Pardot prospect ID of the prospect for the target list membership.

_read_by_id_ Returns the data for the list membership specified by id, the Pardot ID of the target list membership.

_update_ Updates the provided data for a list membership specified by list_id and prospect_id. list_id is the Pardot list ID of the list and prospect_id is the Pardot prospect ID of the prospect for the target list membership. Fields that are not updated by the request remain unchanged.

_update_by_id_ Updates the provided data for a list membership specified by id, the Pardot ID of the target list membership. Fields that are not updated by the request remain unchanged.