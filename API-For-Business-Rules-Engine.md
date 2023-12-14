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
* `slice`: mandatory, the realmslice in which the call will operate
* `app`: mandatory, the app name to which this schema will belong. This app must be present in the `app` table for this realm.
* `class`: mandatory, the name of the class of instances this schema will apply to. This is a one-word string which will follow the rules of identifiers for modern programming languages, and will be all lower-case.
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
* `app`: mandatory, the ID of the app with which this schema is associated. This app ID must be present in the `app` table for this realm.
* `class`: mandatory, the ID of the class whose schema is being updated. This is just a string, which must follow the rules for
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
        "id": 734,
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
        "id": 2215,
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
    "id": 5824,
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus",
    "is_active": false,
    "is_internal": true,
    "ruleset": "{ some JSON block }",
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
