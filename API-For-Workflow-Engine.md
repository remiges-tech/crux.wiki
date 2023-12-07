These web service calls will allow callers to
* manage workflow schemas
* manage workflows
* step through a workflow process by querying the workflow engine (WFE)

## `WFschemaNew()`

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
* `app`: mandatory, the app name to which this schema will belong
* `class`: mandatory, the name of the workflow process this schema will apply to
* `patternschema`, `actionschema`: mandatory, the JSON blocks which define the schema

**Processing**

The calling user must have `schema` capabality for this app.

The system will do a full verification of the two JSON blocks and store the data in a new record in the `schema` table, setting `BRWF` to `W`.

**Response**

If the call is successful, the `data` block will be empty. Possible errors all the checks on all the parameters.

## `WFschemaUpdate()`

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
* `app`: mandatory, the ID of the app with which this schema is associated. The app ID must be present in the `app` table for this realm.
* `class`: mandatory, the ID of the workflow process whose schema is being updated.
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

