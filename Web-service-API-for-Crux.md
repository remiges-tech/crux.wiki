This page includes documentation for all web service calls for Crux, including overall management, the BRE and WFE.

This page will only make sense after the following pages have been studied:
* [Crux conceptual design](Conceptual-design)
* [BRE implementation](BRE-Implementation)
* [Workflow engine implementation](Workflow-Engine-Implementation)
* The [access control model](access-control) for Crux, and for good measure
* The [Crux database schema](Crux-database-schema)

## Authentication and access control

All web service calls are authenticated. The authentication token is obtained from the Identity Management System (IMS) integrated with your Crux installation. Crux checks that the token is valid, by querying the IMS.

Since all calls are authenticated, all users already operate within their own realm. All operations have their realm as an implicit outer border of their scope.

## Summary of calls

### Basic operations, for overall Crux

* System management:
  * `appNew()`: create a new app
  * `appUpdate()`: update any of the attributes of an app
  * `appDelete()`: delete an existing app
  * `appList()`: get a list of apps
  * `setConfig()`: set one or more global configuration parameters of the engine
  * `getConfig()`: get values of one or more global config parameters of the engine
  * `capGrant()`: grant a capability to a user
  * `capRevoke()`: revote a user's capability
  * `userDeact()`: inform Crux that this user will not be able to perform any operations on Crux. All capabilities associated with the user will be retained and remembered.
  * `userActivate()`: activate a user, the reverse of `userDeact()`. All capabilities associated with the user will be remembered and will become active.
  * `activate()`/`deactivate()`: activates or deactivates Crux for the calling user's realm. A deactivated Crux will allow exactly one call: `activate()`.

### BRE API

The BRE must support the following set of operations:
* Schema management:
  * `schemaAdd()`: add a new rule schema, for a new class
  * `schemaUpdate()`: update an existing schema
  * `schemaDelete()`: delete an existing schema
  * `schemaList()`: list all the schema for all classes
  * `schemaGet()`: get the full schema for one class, given the class name
* Ruleset management:
  * `rulesetAdd()`: add a new ruleset for a class, with one or more rules
  * `rulesetUpdate()`: update an existing ruleset
  * `rulesetDelete()`: delete a ruleset
  * `rulesetList()`: list all rulesets for a class
  * `rulesetGet()`: get the full ruleset, given the class name and the ruleset name
* Query the BRE and get the list of actions and attributes for an entity:
  * `applyRules()`: submit an entity and pull out the final set of tasks and properties. This call will fail unless the `inputentity` carries all the attributes listed in the schema of its class. This call will take a parameter `trace`, type boolean, which, if `true`, will generate a big runtime trace data structure giving full details of the run of `applyRules()`

All the calls will take `realm` and `app` as parameters. The namespace of the objects will be divided based on this `(realm,app)` tuple.

The database will be, by default, Postgres, but can be any other RDB which supports JSON columns.

The schema CRUD calls will take a `class` as parameter. A specific schema will have a unique `(realm,app,class)` tuple in the entire system.

The CRUD calls for schema update and delete calls will supply a value of `ver` which will need to match the one in the DB. The call will return success and in the case of update, the new version, which will be one more than the one supplied in the request. The same version control will apply to rulesets.

SetConfig() and GetConfig(): we don't know what configs to set, but in principle the calls are a good idea. The configs will apply only to the corresponding `realm`.

SetAuth() and GetAuth(): we will support four capabilities: `root`, `schema`, `rules`, and `applyrules`. These capabilities will apply to a `realm`. These calls will grant or revoke access capabilities to specific users. These two calls themselves can only be called by a user with the `root` capability for that `realm`.

### WFE API

The list of function calls the Crux client library will have. Some will make calls to the engine, others may not. All client state is maintained outside the engine, therefore, any workflow state to be maintained is done by the client library directly by storing data in a Crux-specific state table in a database.

### `schemaAdd()`

### `schemaUpdate()`

### `schemaDelete()`

### `schemaDelete()`

### `schemaGet()`

### `workflowAdd()`

### `workflowUpdate()`

### `workflowDelete()`

### `workflowDelete()`

### `workflowGet()`

### `new()`

This call will create a new record for a new instance in the workflow state table.

#### Request

* instance ID: string
* workflow: string, name of the workflow set with which the traversal will be started
* other administrative fields like who, which application, which module, blah blah
* `trace`: boolean. If `true`, it will generate a trace data structure of everything done during the call, and return this in the response.

#### Operation

This call will create a record in the workflow state table with `step = START`, `done = false`.

#### Response

* row: integer, unique key, internally generated

### `mark_done()`

This function will retrieve the current step of this workflow instance from the workflow state table, call the workflow engine, get its response, update the table, and return the response to the caller.

#### Request

* instance ID: string
* instancedata: array of `struct cruxinstanceattr` (defined elsewhere)
* workflow: string, as supplied in the `new()` call or as returned from a previous call to `get_next()`
* step: string, as returned from a previous call to `get_next()`
* stepsucceeded: boolean, specifying whether the current step succeeded or failed
* `trace`: boolean. If `true`, it will generate a trace data structure of everything done during the call, and return this in the response.


#### Operation

This call will pull out the unique record matching the 3-tuple (instance, workflow, step) from the state table and attempt to mark it `done = true`. At that point, one of three scenarios is possible:
* this step is a sequential step, the workflow is not complete, and there are no concurrent steps executing. In that case, the call will query the workflow engine, get the next step, and return this to the caller. The next step could be `END`, in which case the following will be done:
  * the code will delete the record from the state table
  * before deleting, it will check whether this flow has a `parent` flow. If yes, then it will check whether this is the the last of a set of concurrent steps of the parent to complete
    * if no, it will return just `ok = true` to the caller, and not provide any other details
    * if yes, then it will
      * clean up all records of all siblings, including itself, from the state table
      * call the workflow engine passing it the `next` step as the current step, and query what is the next step for the parent flow
      * do this iteratively, "rolling up" the parent flow, then the grandparent flow, till
        * it either reaches an incomplete ancestor flow, in which case it'll return the next step for this ancestor to the caller, or
        * it reaches the root of the flow tree for this instance, and that root flow is found to have reached its end, in which case it will return the name of the root workflow and indicate completion of that workflow to the caller.
* this step is one of a set of concurrent steps, and other steps are still executing. In that case, the code will just return `ok = true` and no additional information. The caller is expected to assume that nothing more needs to be done for this workflow here at the moment.
* this step is one of a set of concurrent steps, and all other steps have completed. In that case, the code will clean up all records of all siblings, call the workflow engine using `next` as the value of the current step, and proceed to "roll up" this flow into its parent as described earlier. The value it will return will depend on what the code discovers about its ancestor flows, as described earlier.

#### Response

Either
* workflow name
* array of one or more step objects, each object with
  * stepname
  * sub-workflow name
* nextstep name (optional)

Or (when the root flow has reached its end)
* workflow name
* `completed = true` 

Or (when the current step or one of its ancestors is a member of a concurrent set and other steps in the set are executing)
* workflow name
* `ok = true`

In any of these cases, the workflow name returned may not be the one sent in the request, in case sub-workflows are "rolled up" and parent workflows are reached.

### `instanceList()`

### `instanceAbort()`

### `instanceGet()`

## Detailed specs

### `appNew()`

Creates a new app in Crux.

#### Request

``` json
{
    "name": "acctkyc",
    "descr": "KYC processing for account opening"
}
```
Both parameters are mandatory. `name` must be a one-word string, which will follow the syntax rules of identifiers in programming languages. `name` must not match any of the reserved names. (Currently, we have only one reserved name, `ALL`. We may add more.) This list of reserved names will be in a source-level constant, `RESERVED_APPNAMES`.

#### Processing

The calling user must have `root` capability.

The call will fail if there is an existing app with the same `name`.

#### Response

If the call succeeds, the response will carry no data. If it fails, then the errors it may return include the usual set of errors plus
* `exists`: an app with this name already exists

### `appUpdate()`

#### Request

``` json
{
    "name": "retailbanking",
    "descr": "Retail Banking for domestic market"
}
```
Both parameters are mandatory. The `name` must identify an existing app, and the description will be updated to the new value.

#### Processing

The calling user must have `root` capability.

The call will fail if there is no app with the `name` specified. For maintaining uniqueness of app names, case will not be distinguishing. In other words, the system will not allow an app to have the name `RetailBanking` if there is already an app named `retailBANKING`. Similarly, it's acceptable for an app in the system to be called `RetailBANKING` and `appUpdate()` to pass the app name as `retailbanking`, and the system will match this value with the existing app. Case is not distinguishing.

#### Response

The call will return no data in the response if it succeeds. If it fails, the response will carry the usual set of possible, including:
* `missing`: there is no app in the system with the `name` given

### `appDelete()`

#### Request

``` json
{
    "name": "retailbanking"
}
```
The parameter is mandatory.

#### Processing

The calling user must have `root` capability.

The call will fail if there is no app with the `name` specified, or if there are assets attached to the app. Assets include rule schema and rulesets.

#### Response

The call will return no data if it succeeds. If it fails, the errors it may return will include
* `missing` for a non-existent app name
* `nonempty` for when the app has assets attached with it

### `appList()`

#### Request

The call will not take any parameters.

#### Processing

The calling user must have `root` capability.

The call will return a list of apps in the realm.

#### Response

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
* `nusers`: the number of users who have app-specific capabilities for this app
* `nrulesetsbre`: the number of BRE rulesets for this app
* `nrulesetswfe`: the number of WFE rulesets for this app

An empty array is possible, with `"status": "success"`, if there are no app in the caller's realm.

### `setConfig()`

Every realm in Crux has some configuration parameters which can be set by the authorised user. The meaning of each config parameter is not documented here, only a generic way in which those parameters may be modified. These parameters have a realm-wide scope.

Configuration parameters are persistent, and persist across restarts of Crux. They also carry a version number which auto-increments, indicating that the value has changed.

The question we have deftly side-stepped in this spec is: will there be a pre-defined set of valid config attributes? Internally, the answer HAS TO BE yes, but till now, we haven't firmed this up, therefore let's just go ahead and build the valid config list as we build Crux. The universe is not linear.

#### Request

``` json
{
    "attr": "LOG_EXPIRY_DAYS",
    "val": "10"
}
```
Both the parameters are mandatory. The first parameter names a configuration attribute and the second supplies a value.

#### Processing

The calling user must have `root` capability.

The attribute internally is set to the value given.

#### Response

The response will carry no data if the call succeeds. The error codes, if the call fails, are the usual suspects.

### `getConfig()`

#### Request

This call will not accept any parameters.

#### Processing

The calling user must have `root` capability.

#### Response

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
An empty array is an acceptable response from a call which succeeds, typically for a new Crux realm. The `ver` attribute indicates the version number of the value of attribute, and is incremented with each `setConfig()`. The `by` names the user ID of the user who did the last `setConfig()`.

All values are returned as strings, even if they semantically mean numeric or boolean quantitites. The Crux config store internally stores all data as strings, and leaves it to the modules which use the values to interpret them as other data types.

### `capGrant()`

This call grants a capability or multiple capabilities to a user.

All capability handling code in Crux which translates from internal enums to external JSON variables carrying strings, will have the benefit of two source-level constants, which will be Go arrays of strings:
* `CAPLIST_REALMLEVEL`
* `CAPLIST_APPLEVEL`

#### Request

``` json
{
    "user": "bertramwooster@patchouli.in",
    "app": [ "retailtrade" ],
    "cap": [ "schema", "rules" ]
}
```
where
* `user`: mandatory, the user who is being granted these capabilities
* `app`: optional, the array of apps for which the capabilities are being granted. For granting realm-level capabilities, the parameter may be omitted. The array, if present, cannot be zero-length.
* `cap`: mandatory, the non-zero-length array of capabilities being granted. If *M* capabilities are listed in `cap` and *K* apps are in `app`, then each of the *M* capabilities will be granted to the user for each of the *K* apps.

It is acceptable if the `app` parameter contains one or more apps, and the `cap` parameter lists a mix of realm-level and app-level capabilities. The call will intelligently assign the realm-level capabilities to the user and ignore the `app` array for this, and then grant the app-level capabilities for the apps listed.

It is acceptable to grant a user a capability which he already had. The operation is idempotent.

#### Processing

The caller must have `root` or `auth` capabilities.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm.  If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of what has been requested. If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

#### Response

The response will return an empty `data` block in the case of success. The list of errors includes `missing`, to indicate that one of the apps or one of the capabilities listed does not exist, or the user ID is invalid.

### `capRevoke()`

#### Request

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

#### Processing

The caller must have `root` or `auth` capability.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm. If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of what has been requested.  If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

#### Response

If the call succeeds, the response will have an empty `data` block. The call will return the usual errors, plus `missing` in case the user ID given is invalid as per the IMS.

### `capList()`

This call will list the users who have any or all of the capabilities specified.

#### Request

``` json
{
    "app": [ "accounts", "sales" ],
    "cap": [ "root", "rules" ]
}
```
where
* `app`: optional parameter, an array of apps
* `cap`: optional, the list of capabilities we are interested in.

Yes, an empty request is acceptable, and it will imply "get all the damned capability grants in the system for everyone, everywhere, for everything".

#### Processing

The caller must have `root` or `auth` capability.

The call will find any user who has been granted any of the `(app, app-level capability)` tuples generated from the `app` and `cap` arrays, and add those details to the result set. After this, the call will see if any of the the capabilities requested is a realm-level one. If yes, it will include all the users who have any of these capabilities.

If the request does not have an `app` parameter, it implies `"app": [ "ALL" ]`. If the request omits the `cap` parameter, ditto.

#### Response

``` json
{
    "capabilities": [{
        "user": "derek@notateam.com",
        "app": "accounts",
        "cap": "rules"
    }, {
        "user": "derek@notateam.com",
        "app": "accounts",
        "cap": "schema"
    }, {
        "user": "derek@notateam.com",
        "cap": "config"
    }]
}
```
where
* `caps` is an array of matching user details, and each element specifies
  * `user`: the user ID
  * `app`: the app name, in case it's an app-level capability
  * `cap`: the capability the user has

As is shown here, realm-level capabilities will be reported without the `app` attribute.

It is acceptable for a successful response to have an empty `data` block, if no user has been granted any of the capabilities specified in the request.

Possible errors from this call can be
* `auth`: for insufficient privilege to perform this operation
* `missing`: if one of the apps or capabilities named is incorrect or invalid

### `capGet()`

This call will get all the capabilities a user has.

#### Request

``` json
{
    "user": "theoden@rohan.middleearth.nz"
}
```
where `user` is a mandatory parameter specifying a user ID whose capabilities are sought.

#### Processing

The caller must have `root` or `auth` capabilities.

The call will check with the IMS (Identity Management System) which Crux is integrated with, to verify that the user ID specified in this call is a valid ID and belongs to the calling user's realm.  If the user ID is invalid in the IMS and Crux had earlier assigned some capabilities to this user, then the call will revoke all capabilities from the user, irrespective of everything else. If such a condition occurs, it will be logged in the activity log with high severity and also in the data-change log.

#### Response

``` json
{
    "capabilities": [{
        "app": "retail",
        "cap": "rules"
    }, {
        "app": "retail",
        "cap": "schema"
    }, {
        "cap": "auth"
    }]    
}
```
where the capabilities, with their optional app associations, are listed in an array. It is acceptable for a successful call to respond with an empty `data` object.

The possible errors from this call will be `auth` (for insufficient privileges) or `missing` (for invalid user ID).