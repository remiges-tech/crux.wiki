This page includes documentation for all web service calls for Crux, including overall management, the BRE and WFE.

This page will only make sense after the following pages have been studied:
* [Crux conceptual design](Conceptual-design)
* [BRE implementation](BRE-Implementation)
* [Workflow engine implementation](Workflow-Engine-Implementation)
* The [access control model](access-control) for Crux, and for good measure
* The [Crux database schema](Crux-database-schema)

## Authentication and access control

Almost all web service calls are authenticated. The authentication token is obtained from the Identity Management System (IMS) integrated with your Crux installation. Crux checks that the token is valid, by querying the IMS.

Since all calls are authenticated, all users already operate within their own realm. All operations have their realm as an implicit outer border of their scope.

All calls which do authorisation checks will allow the call to pass through if the user has `root` capability. Therefore, this fact is not mentioned in the call details below, except for calls which require specifically only `root` capability.

# The management API

## `appNew()`

Creates a new app in Crux.

**Request**

``` json
{
    "name": "acctkyc",
    "descr": "KYC processing for account opening"
}
```
Both parameters are mandatory. `name` must be a one-word string, which will follow the syntax rules of identifiers in programming languages. `name` must not match any of the reserved names. (Currently, we have only one reserved name, `ALL`. We may add more.) This list of reserved names will be in a source-level constant, `RESERVED_APPNAMES`.

**Processing**

The calling user must have `root` capability.

The call will fail if there is an existing app with the same `name`. The call will record the new app's name preserving case, so the caller gets to decide whether she wants to see `RetailBanking` or `retailbanking`.

**Response**

If the call succeeds, the response will carry no data. If it fails, then the errors it may return include the usual set of errors plus
* `exists`: an app with this name already exists

## `appUpdate()`

**Request**

``` json
{
    "name": "retailbanking",
    "descr": "Retail Banking for domestic market"
}
```
Both parameters are mandatory. The `name` must identify an existing app, and the description will be updated to the new value.

**Processing**

The calling user must have `root` capability.

The call will fail if there is no app with the `name` specified. For maintaining uniqueness of app names, case will not be distinguishing. In other words, the system will not allow an app to have the name `RetailBanking` if there is already an app named `retailBANKING`. Similarly, it's acceptable for an app in the system to be called `RetailBANKING` and `appUpdate()` to pass the app name as `retailbanking`, and the system will match this value with the existing app.

**Response**

The call will return no data in the response if it succeeds. If it fails, the response will carry the usual set of possible, including:
* `missing`: there is no app in the system with the `name` given

## `appDelete()`

**Request**

``` json
{
    "name": "retailbanking"
}
```
The parameter is mandatory.

**Processing**

The calling user must have `root` capability.

The call will fail if there is no app with the `name` specified, or if there are assets attached to the app. Assets include schema and rulesets.

If the app is to be deleted, and there are cap grants to users for this app in the `capgrant` table, then those capability grants are deleted too.

**Response**

The call will return no data if it succeeds. If it fails, the errors it may return will include
* `missing` for a non-existent app name
* `nonempty` for when the app has assets attached with it

## `appList()`

**Request**

The call will not take any parameters.

**Processing**

The calling user must have `report` capability.

The call will return a list of apps in the realm.

**Response**

``` json
{
    "apps": [{
        "name": "retailbanking",
        "descr": "Retail banking for domestic accounts",
        "createdat": "2024-04-09T22:40:19Z",
        "createdby": "alansoames@kentuckydarbar.com",
        "nusers": 12,
        "nrulesetsbre": 5,
        "nrulesetswfe": 2
    }, {
        "name": "logistics",
        "descr": "Logistics and Shipping",
        "createdat": "2024-04-09T22:15:43Z",
        "createdby": "alansoames@kentuckydarbar.com",
        "nusers": 7,
        "nrulesetsbre": 3,
        "nrulesetswfe": 12
    }]
}
```
where the response carries an array of apps, and for each app, the following details are returned
* `name`: the unique name of that app
* `descr`: the description
* `createdat`, `createdby`: the creation timestamp and username for the app
* `nusers`: the number of users who have one or more app-specific capabilities for this app
* `nrulesetsbre`: the number of BRE rulesets for this app
* `nrulesetswfe`: the number of WFE rulesets for this app

An empty array is possible, with `"status": "success"`, if there are no app in the caller's realm.

## `realmsliceNew()`

Creates a new slice of a realm. A slice contains one full set of all configuration parameters (`configSet()`, `configGet()`), all schema and all rulesets. Apps and users are at the realm level, not at the slice level.

A realm slice has the following attributes:
* an integer ID
* a description string, for human reference
* an `active` boolean flag
* an optional timestamp for future activation or deactivation

(There are other attributes, which are all housekeeping fields.)

**Request**

``` json
{
    "copy": 3,
    "descr": "Rules post rationalisation before COFEPOSA, 10 Feb 23",
    "app": [ "retailsales", "accounts" ]
}
```

where
* `copy` is the ID of another slice, which will be replicated to create the realm. Optional parameter. If omitted, then the new realm will have no config parameters, no schema and no rulesets.
* `descr`: optional string parameter, which will be recorded against the slice for future reference
* `app`: optional, a list of app names. If specified, then only the listed apps will be copied to the new realmslice. This parameter is ignored unless `copy` is specified too.

**Processing**

The calling user must have `root` access.

The system will create a new slice in the caller's realm, and if `copy` is specified and belongs to the same realm, then it will make a complete copy of all schema and rulesets from the source slice. If `app` is specified, then instead of a complete copy, all schema of only the listed apps, and all rulesets associated with those schema, will be copied.

The newly created slice will be born active, and with no future timestamp.

**Response**

``` json
{
    "id": 15
}
```
where the new slice ID will be returned. Possible errors include
* `missing`, in case the source slice does not exist in this realm

## `realmsliceActivate()`

**Request**

``` json
{
    "id": 50,
    "from": "2024-10-11T00:00:30Z"
}
```
where
* `id` is the mandatory parameter which specifies the slice to activate
* `from` is an optional timestamp parameter specifying from when the slice will be activated. This timestamp must be in the future.

**Processing**

The calling user must have `root` capabilities and must belong to the realm to which this slice belongs.

The call is idempotent.

If the slice was already active, and a `from` is specified, then the slice will be deactivated, prior activation and deactivation timestamps will be dropped, and this new timestamp for activation will be set.

If the slice was inactive and a `from` is specified, prior activation and deactivation timestamps will be dropped and this new timestamp for activation will be set.

If no `from` is specified, then the desired state change will be effected immediately, and any prior timestamps will be dropped.

**Response**

A successful call will have an empty `data` block. Possible error codes include `tooearly` in case the timestamp is specified and is not in the future.

## `realmsliceDeactivate()`

**Request**

``` json
{
    "id": 23,
    "from": "2025-10-05T00:05:30Z"
}
```
where
* `id`: mandatory, is the ID of the slice to deactivate
* `from`: optional, a timestamp in the future from when the slice will be deactivated

**Processing**

The calling user must have `root` capability and must belong to the realm to which this slice belongs

The call is idempotent.

If the slice was already active, and a `from` is specified, then prior activation and deactivation timestamps will be dropped, and this new timestamp for deactivation will be set.

If the slice was inactive and a `from` is specified, then the slice will be activated, prior activation and deactivation timestamps will be dropped and this new timestamp for activation will be set.

If no `from` is specified, then the desired state change will be effected immediately and prior timestamps will be dropped.

**Response**

A successful call will have an empty `data` block. Possible error codes include `tooearly` in case the timestamp is specified and is not in the future.

## `realmsliceList()`

**Request**

The request will be empty.

**Processing**

The calling user must have the `report` capability.

**Response**

``` json
{
    "slices": [{
        "id": 5,
        "descr": "Initial slice",
        "active": true,
        "deactivateat": "2024-05-01T10:00:00Z",
        "createdat": "2021-05-04T10:05:12Z",
        "createdby": "SYSTEM"
    }, {
        "id": 12,
        "descr": "After business re-structuring, post 23 May 22",
        "active": false,
        "createdat": "2022-07-14T10:05:12Z",
        "createdby": "some username string"
    }, {
        "id": 19,
        "descr": "Temp rules, testing",
        "active": true,
        "createdat": "2023-01-11T00:39:34Z",
        "createdby": "some username string"
    }]
}
```
The response for a successful call will have the array `slices`, which will never be empty. New realms are created with one realm slice.

The array elements have the following fields:
* `id`: the unique ID of the slice. This may not be globally unique in a Crux installation, but will be unique in one realm
* `descr`: a description string, which is stored for human reference, may be of zero length
* `active`: boolean, indicating whether the slice is active at this point in time
* `activateat`, `deactivateat`: optional timestamp fields indicating that a future activation or deactivation has been set against this slice. If there is an `activateat` timestamp, it will mean that the slice is inactive at the current point. If there is a `deactivateat` timestamp, it will mean that the slice is active at the current point.
* `createdat`: timestamp indicating when the slice was created
* `createdby`: a string indicating the user ID of the user who made the `realslice_new()` call. The string will have the value `"SYSTEM"` if it was created from the back-end without any call from any user, typically only for the initial slice.

## `realmslicePurge()`

**Request**

This call will not have any parameters.

**Processing**

The calling user must have the `root` capability.

The call will delete and physically release resources for all slices, including their config attributes, schema and rulesets, which are in the inactive state at the time of the call.

**Response**

If successful, the call will return no data.

## `configSet()`

Every realm in Crux has some configuration parameters which can be set by the authorised user. The meaning of each config parameter is not documented here, only a generic way in which those parameters may be modified. These parameters have a realmslice-wide scope.

Configuration parameters are persistent, and persist across restarts of Crux. They also carry a version number which auto-increments when the value is updated, indicating that the value has changed.

The question we have deftly side-stepped in this spec is: will there be a pre-defined set of valid config attributes? Internally, the answer HAS TO BE yes, but till now, we haven't firmed this up, therefore let's just go ahead and build the valid config list as we build Crux. The universe is not linear.

One of the things to understand about our current model of `configSet()` is that the new value gets active the instant the call is made. There is no mechanism to "queue" a new value and tell the system only to switch to the new value after Ganesh Chaturthi.

**Request**

``` json
{
    "attr": "LOG_EXPIRY_DAYS",
    "val": "10"
}
```
Both the parameters are mandatory. The first parameter names a configuration attribute and the second supplies a value.

**Processing**

The calling user must have `root` capability.

The attribute internally is set to the value given. If the attribute did not exist in the repository, a new attribute-value pair is added. When adding, the `attr` string is converted to full upper-case.

**Response**

The response will carry no data if the call succeeds. The error codes, if the call fails, are the usual suspects.

## `configGet()`

**Request**

This call will not accept any parameters.

**Processing**

The calling user must have `root` capability.

**Response**

The call will return an array something like this:
``` json
{
    "config": [{
        "attr": "LOG_EXPIRY_DAYS",
        "val": "10",
        "ver": 103,
        "by": "davidnichols@tantamount.xyz"
    }, {
        "attr": "RATE_THROTTLE_PER_CALLER",
        "val": "20",
        "ver": 22,
        "by": "kattukaran@domicile.eu"
    }, {
        "attr": "QUERY_IP_WHITELIST",
        "val": "10.3.100 10.3.97",
        "ver": 33,
        "by": "tonybenett@ipchk.com"
    }]
}
```
An empty array is an acceptable response from a call which succeeds, typically for a new Crux realm. The `ver` attribute indicates the version number of the value of attribute, and is incremented with each `configSet()`. The `by` names the user ID of the user who did the last `configSet()`.

All values are returned as strings, even if they semantically mean numeric or boolean quantitites. The Crux config store internally stores all data as strings, and leaves it to the modules which use the values to interpret them as other data types.

## `capGrant()`

This call grants a capability or multiple capabilities to a user.

All capability handling code in Crux which translates from internal enums to external JSON variables carrying strings, will have the benefit of two source-level constants, which will be Go arrays of strings:
* `CAPLIST_REALMLEVEL`
* `CAPLIST_APPLEVEL`
These strings will be the reference strings to compare and validate JSON values against.


**Request**

``` json
{
    "user": "bertramwooster@patchouli.in",
    "app": [ "retailtrade" ],
    "cap": [ "schema", "rules" ]
    "from": "2024-05-20T10:05:00Z",
    "to": "2024-05-31T10:05:00Z",
}
```
where
* `user`: mandatory, the user who is being granted these capabilities
* `app`: optional, the array of apps for which the capabilities are being granted. For granting realm-level capabilities, the parameter may be omitted. The array, if present, cannot be zero-length.
* `cap`: mandatory, the non-zero-length array of capabilities being granted. If *M* capabilities are listed in `cap` and *K* apps are in `app`, then each of the *M* capabilities will be granted to the user for each of the *K* apps.
* `from` and `to`: two timestamps, in the format which matches our standards, specifying the period during which this set of capabilities will be valid. They are both optional. If specified, they must be in future, and the `to` must be after `from` (common sense).

It is acceptable if the `app` parameter contains one or more apps, and the `cap` parameter lists a mix of realm-level and app-level capabilities. The call will intelligently assign the realm-level capabilities to the user while ignoring the `app` array for this, and then grant the app-level capabilities for the apps listed.

It is acceptable to grant a user a capability which he already had. The operation is idempotent.

**Processing**

The caller must have `auth` capabilities.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm.  If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of what has been requested. If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

The values in `app` and `cap` may be mixed-case, but the system will match the values with records in the repository in a case-insensitive manner.

The `from` and `to`, if present in the call, may over-write existing values in the `capgrants` table in case the capability had already been assigned to the user earlier.

**Response**

The response will return an empty `data` block in the case of success. The list of errors includes `missing`, to indicate that one of the apps or one of the capabilities listed does not exist, or the user ID is invalid.

## `capRevoke()`

**Request**

``` json
{
    "user": "bertramwooster@patchouli.in",
    "app": [ "retailtrade" ],
    "cap": [ "schema", "rules" ]
}
```
where the parameters mean exactly the same thing as for `capGrant()`. And like for `capGrant()`, this is an idempotent operation, and therefore it is acceptable to try to revoke a right from a user which she does not have.

There is a special app name which may be passed in the `app` array: `ALL`. If this app name is passed, then all other app names passed are ignored, and the call will treat the request as applying to all apps for which the user has rights.

There is a special capability name, `ALL`, which may be passed in the `cap` array, and this will be treated similarly to `ALL` apps.

**Processing**

The caller must have `auth` capability.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm. If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of what has been requested.  If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

If the call has requested `ALL` in the `app` and/or the `cap` arrays, there must be a special log entry in the activity log just to note this fact.

The values in `app` and `cap` may be mixed-case, but the system will match the values with records in the repository in a case-insensitive manner.

If the `cap` array includes `root`, the calling user must have `root` capability; `auth` is not enough. The entire call will fail with the `auth` error code if such an attempt is made.

If the `cap` array includes `root`, the system will verify that there will be at least one user with the `root` capability even after the revocation. Else, the call will return with the `auth` error code and a high severity error will be logged in the activity log.

**Response**

If the call succeeds, the response will have an empty `data` block. The call will return the usual errors, plus `missing` in case the user ID given is invalid as per the IMS.

## `capList()`

This call will list the users who have any or all of the capabilities specified.

**Request**

``` json
{
    "app": [ "accounts", "sales" ],
    "cap": [ "root", "rules" ]
}
```
where
* `app`: optional parameter, an array of apps, in which case only those cap-grants granted for these apps will be selected
* `cap`: optional, the list of capabilities we are interested in. If specified, only those cap-grants which refer to any of these capabilities will be selected.

Yes, an empty request is acceptable, and it will imply "get all the damned capability grants in the system for everyone, everywhere, for everything".

The values in `app` and `cap` may be mixed-case, but the system will match the values with records in the repository in a case-insensitive manner.

**Processing**

The caller must have `auth` capability.

The call will find any user who has been granted any of the `(app, app-level capability)` tuples generated from the `app` and `cap` arrays, and add those details to the result set. After this, the call will see if any of the the capabilities requested is a realm-level one. If yes, it will include all the users who have any of these capabilities.

If the request does not have an `app` parameter, it implies `"app": [ "ALL" ]`. If the request omits the `cap` parameter, ditto.

**Response**

``` json
{
    "capabilities": [{
        "user": "derek@notateam.com",
        "app": "Accounts",
        "cap": "rules",
        "setat": "some timestamp",
        "setby": "user@somewhere.com"
    }, {
        "user": "derek@notateam.com",
        "app": "Accounts",
        "cap": "schema"
        "setat": "some timestamp",
        "setby": "user@somewhere.com"
    }, {
        "user": "derek@notateam.com",
        "cap": "config",
        "from": "2024-04-01T05:30:00Z"
        "setat": "some timestamp",
        "setby": "user@somewhere.com"
    }]
}
```
where
* `caps` is an array of matching user details, and each element specifies
  * `user`: the user ID
  * `app`: the app name, in case it's an app-level capability
  * `cap`: the capability the user has
  * `from` and `to`: present in case the capability record had start and end times set
  * `setby` and `setat`: mandatory in each record, carrying administrative data

As is shown here, realm-level capabilities will be reported without the `app` attribute.

It is acceptable for a successful response to have an empty `data` block, if no user has been granted any of the capabilities specified in the request.

Possible errors from this call can be
* `auth`: for insufficient privilege to perform this operation
* `missing`: if one of the apps or capabilities named is incorrect or invalid

## `capGet()`

This call will get all the capabilities a user has.

**Request**

``` json
{
    "user": "theoden@rohan.middleearth.nz"
}
```
where `user` is a mandatory parameter specifying a user ID whose capabilities are sought.

**Processing**

The caller must have `auth` capabilities.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm.  If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of everything else. If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

**Response**

``` json
{
    "capabilities": [{
        "app": "retail",
        "cap": "rules",
        "setby": "someone@nowhere.in",
        "setat": "some timestamp"
    }, {
        "app": "retail",
        "cap": "schema"
        "setby": "someone@nowhere.in",
        "setat": "some timestamp"
    }, {
        "cap": "auth",
        "from": "2024-05-01T05:30:00Z",
        "to": "2024-05-31T05:29:59Z",
        "setby": "someone@nowhere.in",
        "setat": "some timestamp"
    }]    
}
```
where the capabilities, with their optional app associations, are listed in an array. It is acceptable for a successful call to respond with an empty `data` object.

The possible errors from this call will be `auth` (for insufficient privileges) or `missing` (for invalid user ID).

## `userDeactivate()`

Deactivating a user prevents the user from invoking any web service of Crux. The last active user with the `root` capability cannot be deactivated. Any web service call attempted by a deactivated user will return with the error code `inactive`.

**Request**

``` json
{
    "user": "theoden@rohan.middleearth.nz",
}
```
where `user` is a mandatory parameter specifying a user ID which is to be deactivated.

**Processing**

The caller must have `auth` capabilities.

The call is idempotent.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the target user ID specified in this call is a valid ID and belongs to the calling user's realm.  If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of everything else. If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

If the deactivation is targeted at the last active user with the `root` capability, the call will fail with the `auth` errorcode.

A user with `root` capability can only be deactivated by another user with the `root` capability.

**Response**

The call, if successful, will return with an empty `data` block.

## `userActivate()`

**Request**

``` json
{
    "user": "theoden@rohan.middleearth.nz",
}
```
where `user` is a mandatory parameter specifying a user ID which is to be activated.

**Processing**

The caller must have the `auth` capabilities. All capabilities the target user had before he was deactivated will be active on activation.

**Response**

If the call is successful, it will return an empty `data` block. Possible errors returned include `auth`.

## `activate()`

This call will activate a deactivated Crux instance. An instance applies to one realm.

**Request**

The body of this request will be empty.

**Processing**

The caller must have the `root` capability.

The call is idempotent.

**Response**

If the call is successful, the `data` block will be empty. Possible errors include `auth`.

## `deactivate()`

This call will deactivate an active Crux instance or one realm.

A deactivated Crux instance will only act upon and process the `activate()` call. All other calls, including subsequent calls to `deactivate()`, will return with the `inactive` error code.

**Request**

The request will take no parameters.

**Processing**

The calling user must have the `root` capability.

This call is not idempotent. Only the first `deactivate()` in a sequence will return success if the caller has the capabilities for the call. Subsequent calls will return with the `inactive` error code.

**Response**

If the call is successful, the `data` block will be empty. Possible errors include `auth`.

# The BRE operations API

These web service calls will allow callers to 
* manage ruleset schemas
* manage rulesets
* get business rules by querying the business rules engine (BRE)

## `BREschemaNew()`

**Request**

``` json
{
    "slice": 34,
    "app": "Retailbanking",
    "class": "retailaccount",
    "patternschema": "Some JSON block",
    "actionschema": "Some JSON block"
}
```
where
* `slice`: mandatory, the realslice in which the call will operate
* `app`: mandatory, the app name to which this schema will belong
* `class`: mandatory, the name of the class of instances this schema will apply to
* `patternschema`, `actionschema`: mandatory, the JSON blocks which define the schema

**Processing**

The calling user must have `schema` capabality for this app.

The system will do a full verification of the two JSON blocks and store the data in a new record in the `schema` table, setting `BRWF` to `B`.

**Response**

If the call is successful, the `data` block will be empty. Possible errors all the checks on all the parameters.

## `BREschemaUpdate()`

**Request**

``` json
{
    "slice": 24,
    "app": "instore_sales",
    "class": "whitegoodsitem",
    "patternschema": "Some JSON block",
    "actionschema": "Some JSON block"
}
```
where
* `slice`: mandatory, the ID of the realmslice in which the operation is being performed
* `app`: mandatory, the ID of the app with which this schema is associated
* `class`: mandatory, the ID of the class whose schema is being updated
* `patternschema`, `actionschema`: optional, the JSON blocks which define the schema, at least one must be supplied.

**Processing**

The calling user must have `schema` capability for this app, and the `realm` of the calling user must match that of the record being updated.

The system will check whether there are any rulesets in the `ruleset` table whose `(slice,app,class)` match this record. If this is true, then the call will fail. In other words, updating a schema is not allowed once rulesets referring to it are defined.

The system will do a full verification of the two JSON blocks and update the `patternschema` and `actionschema` for this record in the `schema` table.

**Response**

If the call is successful, no data will be present in the response. Possible errors include
* `missing`, if there is no schema with this tuple of `(slice,app,class)`
* `auth`, if the user does not have the capability or his realm does not match that of the record being updated,
* `datafmt`, if the JSON blocks submitted are flawed

## `BREschemaDelete()`

**Request**

``` json
{
    "slice": 5,
    "app": "retailsales",
    "class": "garmentitems"
}
```
where the tuple `(slice,app,class)` identify one schema in a realm.

**Processing**

The calling user must have `schema` capabality for this app, and must belong to the same `realm` as the record being deleted.

The system will check whether there are any rulesets in the `ruleset` table whose `(slice,app,class)` match this record. If this is true, then the call will fail. Else, the record will be deleted.

**Response**

If the call is successful, no data will be present in the response.

## `BREschemaList()`

**Request**

``` json
{
    "slice": 6,
    "app": "forex",
    "class": "odirouting"
}
```
where
* `slice`: optional, the ID of the realmslice from where the schemas will be listed
* `app`: optional, selects all schema of this realm which belong to the app
* `class`: optional, selects all schema of this class

All these are filter parameters.

**Processing**

The calling user must have the `report`, `ruleset` or `schema` capability. Selecting the set of schema is done in this manner:

```
If the user does not have "report" or "root" capabilities, then
    if app parameter is present then
        if the named app matches one of the apps for which the user has "ruleset" or "schema" capabilities, then
            selectedset = the schema of that app
        else
            generate "auth" error
        endif
    else
        selectedset = the schema of all the apps for which the user has "ruleset" or "schema" rights
    endif
else
    if the app parameter is present then
        selectedset = the schema of that app
    else
        selectedset = the schema of all the apps in the realm
    endif
endif
```
The call returns some of the key fields of all matching schema records, but not the actual schema JSON blocks.

**Response**

``` json
{
    "schemas": [{
        "slice": 4,
        "app": "forex",
        "class": "domesticrouting",
        "createdby": "gonita@frappe.cn",
        "createdat": "2024-01-03T04:51:31Z",
        "editedby": "mannata@frappe.cn",
        "editedat": "2024-01-05T09:01:26Z"
    }, {
        "slice": 4,
        "app": "forex",
        "class": "domesticrouting",
        "createdby": "jacknick@frappe.cn",
        "createdat": "2024-01-03T04:51:31Z",
        "editedby": "jillconti@frappe.cn",
        "editedat": "2024-01-05T09:01:26Z"
    }, {
        "slice": 4,
        "app": "forex",
        "class": "intlrouting",
        "createdby": "jacknick@frappe.cn",
        "createdat": "2024-01-03T04:51:31Z",
        "editedby": "jillconti@frappe.cn",
        "editedat": "2024-01-05T09:01:26Z"
    }]
}
```
where
* `schemas` is an array of matching schemas with each element containing
  * `slice`: the realmslice to which this schema belongs
  * `app`: the app name to which the schema belongs
  * `class`: the class for which this schema applies
  * `createdat`, `createdby`, `editedat`, `editedby`: administrative trace fields

The tuple `(slice,app,class)` will be unique in a realm.

## `BREschemaGet()`

**Request**

``` json
{
    "slice": 4,
    "app": "accountsHO",
    "class": "mis"
}
```
all three parameters are mandatory. This combination will identify a unique schema in the realm of the user.

**Processing**

The calling user must have `schema` or `ruleset` capability for the app to which this schema belongs and must belong to the same realm as the schema record. If the caller has `root` or `report` capability, then she may apply this call to any schema in her realm.

**Response**

``` json
{
    "slice": 6,
    "app": "retailBANK",
    "class": "custonboarding",
    "patternschema": "some JSON block",
    "actionschema": "some JSON block",
    "createdat": "some timestamp",
    "createdby": "some user",
    "editedat": "some timestamp",
    "editedby": "some user"
}
```
where these fields are picked up straight from the `schema` table. Possible errors include the usual ones.

## `BRErulesetNew()`

**Request**

``` json
{
    "slice": 59,
    "app": "Retailbanking",
    "class": "retailaccount",
    "name": "aadhaarchkdomestic",
    "is_internal": true,
    "ruleset": "some JSON block"
}
```
where
* `slice`: mandatory, the ID of the realmslice in which this ruleset is being created
* `app`: mandatory, the app name to which this ruleset belongs
* `class`: mandatory, the name of the class of instances this ruleset works on
* `name`: mandatory, the ruleset name, must be unique for the `(slice, app, class)` tuple
* `is_internal`: mandatory, a boolean flag set by the caller and just remembered by the server
* `ruleset`: mandatory, the JSON block which holds the actual set of rules

**Processing**

The caller must have the `ruleset` capability for the app named in the call, and the `app` must belong to the same realm as the calling user's realm. The `schema` table must have a schema record with this `(realm,slice,app,class)` tuple.

The call must validate the JSON block for all possible validations, including cross-validations against the schema, **but not for referential integrity with other rulesets pointed to by this one**, and then create a ruleset record in the `ruleset` table. The idea here is that a ruleset, when created, may not fully satisfy all referential integrity requirements to other rulesets. These must be checked before the ruleset is activated.

The newly created ruleset will have `is_active` as `false`.

**Response**

A successful call's response will have an empty `data` block.

## `BRErulesetUpdate()`

**Request**

``` json
{
    "slice": 5,
    "app": "retailbanking",
    "class": "newcustomer",
    "name": "aadhaardomestic"
    "ruleset": "some JSON block"
}
````
where all parameters are mandatory. The `(slice,app,class,name)` tuple will uniquely identify a single ruleset if it exists.

**Processing**

The calling user must have the `ruleset` capability for the app this ruleset belongs to, and must belong to the same realm this ruleset belongs to. The ruleset must have `is_active` as `false`; an active ruleset cannot be updated.

The call will validate all aspects of the JSON block, cross-verify it against the schema it refers to, **but not check referential integrity for pointers to other rulesets this ruleset refers to**, before updating the `ruleset` table.

**Response**

If the call succeeds, the `data` block is empty.

## `BRErulesetDelete()`

**Request**

``` json
{
    "slice": 5,
    "app": "retailbanking",
    "class": "newcustomer",
    "name": "aadhaardomestic"
}
```
where all four parameters are mandatory and uniquely identify a single ruleset if it exists.

**Processing**

The calling user must have `schema` capability for the app this ruleset belongs to, and must belong to the same realm as this ruleset. The ruleset must be inactive.

**Response**

If the call succeeds, the `data` block will be empty.

## `BRErulesetList()`

**Request**

``` json
{
    "slice": 4,
    "app": "steeringcommittee",
    "class": "newmember",
    "name": "initialchks",
    "is_active": false,
    "is_internal": true
}
```
where all parameters are optional.

**Processing**

The caller must have `ruleset` or `root` capabilities.

```
If the user does not have root capabilities, then
    if app parameter is present then
        if the named app matches the name of one of the apps for which the user has "ruleset" rights, then
            selectedset = the rulesets of that app
        else
            generate "auth" error
        endif
    else
        selectedset = the rulesets of all the apps for which the user has "ruleset" rights
    endif
else
    if the app parameter is present then
        selectedset = the rulesets of that app
    else
        selectedset = the rulesets of all the apps in the realm
    endif
endif
```
The other parameters are all used as filters to pick the rulesets which match.

**Response**

``` json
{
    "rulesets": [{
        "slice": 66,
        "app": "steeringcommittee",
        "class": "members",
        "name": "newmemberchk",
        "is_active": false,
        "is_internal": false,
        "createdat": "some timestamp",
        "createdby": "some user",
        "editedat": "some timestamp",
        "editedby": "some user"
    }, {
        "slice": 5,
        "app": "steeringcommittee",
        "class": "members",
        "name": "goldstatus",
        "is_active": true,
        "is_internal": false,
        "createdat": "some timestamp",
        "createdby": "some user",
        "editedat": "some timestamp",
        "editedby": "some user"
    }]
}
```
where the response will contain an array of ruleset entries, and the fields in each ruleset will be picked up from the `ruleset` table.

## `BRErulesetGet()`

**Request**

``` json
{
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus"
}
```
where all four parameters are mandatory and they together uniquely identify a single ruleset.

**Processing**

The caller must have `ruleset` capability for the app to which this ruleset belongs. A caller with `root` rights may apply the call to any ruleset in her realm.

**Response**

``` json
{
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus",
    "is_active": false,
    "is_internal": true,
    "ruleset": "some JSON block",
    "createdat": "some timestamp",
    "createdby": "some username",
    "editedat": "some timestamp",
    "editedby": "some username"
}
```
where the fields are all pulled out from the `ruleset` table.

## `BRErulesetActivate()`

**Request**

``` json
{
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus"
}
```
where all four parameters are mandatory and they together uniquely identify a single ruleset to activate.

**Processing**

The caller must have `ruleset` capability for the app to which the target ruleset belongs.

The call will verify all referential integrity from this ruleset to all other rulesets it refers to, up to arbitrary depth (with cycle-breaking logic for cyclic references), and if it discovers that one of the rulesets referred to does not exist, then it will return with an error code of `missing`. During the traversal it will verify that all the rulesets traversed belong to the same `realm`,``slice`, app`, `class`, and if this check fails, it will return with the `mismatch` error code. If there are no missing targets of references, and if any of the rulesets thus traversed is inactive, it will activate them (by updating their records in the database) and load them to the BRE cache. It will then also set this ruleset's `is_active` to `true` (in the database), load it into cache, and return. 

**Response**

If the call succeeds, the response will be
``` json
{
    "ntraversed": 14,
    "nactivated": 3
}
```
where the fields give some statistics of the graph traversal.

## `BRErulesetDeactivate()`

**Request**

``` json
{
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus"
}
```
where all four parameters are mandatory and they together uniquely identify a single ruleset to deactivate.

**Processing**

The calling user must have `ruleset` capability in the app to which the target ruleset belongs.

The call will set `is_active` to `false` and return.

**Response**

If the call succeeds, the `data` block in the response will be empty.

## `BREapplyRules()`

This call applies business rules to an entity and returns a result set of tasks and properties.

**Request**

``` json
{
    "slice": 5,
    "entity": { },
    "ruleset": "aadhaarkyc",
    "trace": 0
}
```
where
* `slice`: mandatory, the realmslice whose ruleset is being used
* `entity`: mandatory, JSON block with all the attributes and values of the entity for which business rules are to be applied. Here shown as an empty block for brevity, since the actual structure of this field is not relevant to this call specification.
* `ruleset`: mandatory, the name of a ruleset to traverse
* `trace`: mandatory, integer, with a value of `0`, `1` or `2`, where `0` means no trace, `1` means shallow trace, and `2` means detailed and deep trace of the rule matching process. See [[traversal-trace-structure]] for documentation of the trace data returned.

**Processing**

The calling user must be authenticated, and the token will be validated with the IMS, and she  must belong to the same realm as the ruleset given in the request, but no special capabilities are required. The IP address from where the request originates must be in the list of addresses and subnets given in the config parameter `QUERY_IP_WHITELIST` (see `configSet()` and `configGet()`).

The following checks will apply:
* The `entity` parameter will be validated to conform to [the structure for representing an entity](BRE-Implementation#representing-one-entity) and 
* will be checked against the schema of its class to ensure compliance. The specific schema record against which the entity will be checked will be the schema identified by the `schemaid` attribute of the ruleset specified in the input parameter `rulesetid`.
* The ruleset specified must have `is_active=true` and `is_internal=false`.
* The ruleset must belong to the same realm, app and class as the entity.

After these hurdles are crossed, the rule matching engine will be invoked and ruleset traversal will start, beginning with the ruleset identified in `rulesetid`. At the end of the traversal, the collected results will be returned. During the traversal, trace data will be collected if `trace` was set to `1` or `2`.

**Response**

``` json
{
    "resultset": {
        "tasks": [ "vipstatus", "noreturns" ],
        "properties": [{
            "attr": "shipby",
            "val": "fedex"
        }, {
            "attr": "yearenddiscount",
            "val": "7"
        }]
    },
    "trace": {
        "start": "some timestamp",
        "end": "some timestamp",
        "entryrealm": "thisrealm",
        :
        :
    }
}
```
The result from a successful call will carry one object called `resultset`, which will have two fields
* `tasks`: an array of zero or more terms each of which will be part of the `actionschema.tasks` array in the schema
* `properties`: an array of zero or more key-value pairs, where each key will be in the list specified in the `actionschema.properties` array

The `data` block in the response will never be empty, but the arrays in `resultset` may be of zero length. If trace was requested, the `data` block may also carry a second object, called `trace`, whose structure is given in [the traversal trace data structure](Traversal-trace-structure).

# The workflow operations API

These web service calls will allow callers to
* manage ruleset schemas
* manage rulesets
* step through a workflow process by querying the workflow engine (WFE)

## `WFschemaNew()`

**Request**

**Processing**

**Response**

## `WFschemaUpdate()`

**Request**

**Processing**

**Response**

## `WFschemaDelete()`

**Request**

**Processing**

**Response**

## `WFschemaList()`

**Request**

**Processing**

**Response**

## `WFschemaGet()`

**Request**

**Processing**

**Response**

## `WorkflowNew()`

**Request**

**Processing**

**Response**

## `WorkflowUpdate()`

**Request**

**Processing**

**Response**

## `WorkflowDelete()`

**Request**

**Processing**

**Response**

## `WorkflowList()`

**Request**

**Processing**

**Response**

## `WorkflowGet()`

**Request**

**Processing**

**Response**

## `WFinstanceNew()`

**Request**

**Processing**

**Response**

## `WFinstanceMarkDone()`

**Request**

**Processing**

**Response**

## `WFinstanceList()`

## `WFinstanceAbort()`

## `WFinstanceGet()`

## `WFsimpleInstanceNew()`

## `WFsimpleInstanceMarkDone()`

## `WFsimpleInstanceList()`

## `WFsimpleInstanceAbort()`

## `WFsimpleInstanceGet()`

