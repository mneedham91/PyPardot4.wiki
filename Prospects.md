The Prospects class queries and uses Pardot prospects. 

If you initialize with p = PardotAPI(), you access the Accounts class with p.prospects

**Methods**

_assign_by_fid_ Assigns or reassigns the prospect specified by fid to a specified Pardot user or group. fid must be a valid CRM FID. One (and only one) of the following parameters must be provided to identify the target user or group: user_email, user_id, or group_id. Returns an updated version of the prospect.

_assign_by_id_ Assigns or reassigns the prospect specified by id to a specified Pardot user or group. One (and only one) of the following parameters must be provided to identify the target user or group: user_email, user_id, or group_id. Returns an updated version of the prospect.

_batchCreate_ Creates new prospects using the provided data in either XML or JSON. See [Endpoints for Batch Processing](http://developer.pardot.com/kb/api-version-4/prospects/#endpoints-for-batch-processing)

_batchUpdate_ Updates prospects using the provided data in either XML or JSON. See [Endpoints for Batch Processing](http://developer.pardot.com/kb/api-version-4/prospects/#endpoints-for-batch-processing)

_batchUpsert_ Updates prospects using the provided <data> in either XML or JSON. See [Endpoints for Batch Processing](http://developer.pardot.com/kb/api-version-4/prospects/#endpoints-for-batch-processing)

_create_ Creates a new prospect using the specified data. email must be a unique email address. May optionally include fid, a crm fid. Returns the new prospect.

_delete_by_fid_ Deletes the prospect specified by fid. Returns True if operation was successful.

_delete_by_id_ Deletes the prospect specified by id. Returns True if operation was successful.

_query_ Returns the prospects matching the specified criteria parameters.

_read_by_email_ Returns data for the prospect specified by email, including campaign assignment, profile criteria matching statuses, associated visitor activities, email list subscriptions, and custom field data. email is the email address of the target prospect.

_read_by_id_ Returns data for the prospect specified by id, including campaign assignment, profile criteria matching statuses, associated visitor activities, email list subscriptions, and custom field data. id is the Pardot ID of the target prospect.

_read_field_by_fid_ Returns the value of the provided field for the prospect specified by fid.

_read_field_by_id_ Returns the value of the provided field for the prospect specified by id.

_unassign_by_fid_ Unassigns the prospect specified by fid. Returns an updated version of the prospect.

_unassign_by_id_ Unassigns the prospect specified by id. Returns an updated version of the prospect.

_upsert_by_email_ Updates the provided data for the prospect specified by email. If a prospect with the provided email address does not yet exist, a new prospect is created using the email value. Fields that are not updated by the request remain unchanged.

_upsert_by_fid_ Updates the provided data for the prospect specified by fid. If an email value is provided, it is used to update the prospect's email address. If a prospect with the provided ID is not found, Pardot searches for a prospect identified by email. If a prospect with the provided email address does not yet exist, a new prospect is created using email value. Fields that are not updated by the request remain unchanged.

_upsert_by_id_ Updates the provided data for the prospect specified by id. If an email value is provided, it is used to update the prospect's email address. If a prospect with the provided ID is not found, Pardot searches for a prospect identified by email. If a prospect with the provided email address does not yet exist, a new prospect is created using email value. Fields that are not updated by the request remain unchanged.

_update_by_fid Updates the provided data for a prospect specified by fid, the Pardot crm fid of the prospect. Fields that are not updated by the request remain unchanged.

_update_by_id Updates the provided data for a prospect specified by id, the Pardot ID of the prospect. Fields that are not updated by the request remain unchanged.

_update_field_by_id_ Updates the provided field for the prospect specified by id. Returns the updated prospect.

_update_field_by_fid_ Updates the provided field for the prospect specified by fid. Returns the updated prospect.