The Opportunities class queries and uses Pardot opportunities. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.opportunities

**Methods**

_create_by_email_ Creates a new opportunity using the specified data. prospect_email must correspond to an existing prospect.

_create_by_id_ Creates a new opportunity using the specified data. prospect_id must correspond to an existing prospect.

_delete_ Deletes the opportunity specified by id, the Pardot ID for the target opportunity. Returns no response on success.

_query_ Returns the opportunities matching the specified criteria parameters.

_read_ Returns the data for the opportunity specified by <id>, the Pardot ID for the target opportunity, including campaign assignment and associated visitor activities.

_update_ Updates the provided data for the opportunity specified by id, the Pardot ID for the target opportunity. Fields that are not updated by the request remain unchanged. Returns an updated version of the opportunity.

_undelete_ Un-deletes the opportunity specified by id, the Pardot ID for the target opportunity. Returns no response on success.