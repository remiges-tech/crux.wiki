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
* `class`: mandatory, the name of the workflow process whose schema is being updated.
* `patternschema`, `actionschema`: optional, the JSON blocks which define the schema, at least one must be supplied.

**Processing**

The calling user must have `schema` capability for this app, and the `realm` of the calling user must match that of the record being updated.

The system will check whether there are any workflows (rulesets) in the `ruleset` table whose `(slice,app,class)` match this record. If this is true, then the call will fail. In other words, updating a schema is not allowed once workflows referring to it are defined.

The system will do a full verification of the two JSON blocks and update the `patternschema` and `actionschema` for this record in the `schema` table.

**Response**

If the call is successful, no data will be present in the response. Possible errors include
* `missing`, if there is no schema with this tuple of `(slice,app,class)`
* `auth`, if the user does not have the capability or his realm does not match that of the record being updated,
* `datafmt`, if the JSON blocks submitted are flawed

## `WFschemaDelete()`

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

The system will check whether there are any workflows in the `ruleset` table whose `(slice,app,class)` match this record. If this is true, then the call will fail. Else, the record will be deleted.

**Response**

If the call is successful, no data will be present in the response.

## `WFschemaList()`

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
* `class`: optional, selects all schema of this workflow process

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
        "class": "nationalrouting",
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
  * `class`: the workflow process for which this schema applies
  * `createdat`, `createdby`, `editedat`, `editedby`: administrative trace fields

The tuple `(slice,app,class)` will be unique in a realm.

## `WFschemaGet()`

**Request**

``` json
{
    "slice": 6,
    "app": "retailBANK",
    "class": "custonboarding"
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

## `WorkflowNew()`

**Request**

``` json
{
    "slice": 59,
    "app": "Retailbanking",
    "class": "retailaccount",
    "name": "aadhaarchkdomestic",
    "is_internal": true,
    "flowrules": "{ some JSON block }"
}
```
where
* `slice`: mandatory, the ID of the realmslice in which this workflow is being created
* `app`: mandatory, the app name to which this workflow belongs
* `class`: mandatory, the name of the workflow process of which this is a ruleset
* `name`: mandatory, the workflow name, must be unique for the `(slice, app, class)` tuple
* `is_internal`: mandatory, a boolean flag set by the caller and just remembered by the server
* `flowrules`: mandatory, the JSON block which holds the actual set of rules for one implementation of this process

**Processing**

The caller must have the `ruleset` capability for the app named in the call, and the `app` must belong to the same realm as the calling user's realm. The `schema` table must have a schema record with this `(realm,slice,app,class)` tuple.

The call must validate the JSON block for all possible validations, including cross-validations against the schema, **but not for referential integrity with other workflows pointed to by this one**, and then create a record in the `ruleset` table. The idea here is that a workflow, when created, may not fully satisfy all referential integrity requirements to other workflows. These must be checked before the workflow is activated.

The newly created workflow will have `is_active` as `false`.

**Response**

A successful call's response will have an empty `data` block.

## `WorkflowUpdate()`

**Request**

``` json
{
    "slice": 5,
    "app": "retailbanking",
    "class": "newcustomer",
    "name": "aadhaardomestic"
    "flowrules": "some JSON block"
}
````
where all parameters are mandatory. The `(slice,app,class,name)` tuple will uniquely identify a single ruleset if it exists.

**Processing**

The calling user must have the `ruleset` capability for the app this ruleset belongs to, and must belong to the same realm this set of flow rules belongs to. The workflow must have `is_active` as `false`; an active workflow cannot be updated.

The call will validate all aspects of the JSON block, cross-verify it against the schema it refers to, **but not check referential integrity for pointers to other rulesets this ruleset refers to**, before updating the `ruleset` table.

**Response**

If the call succeeds, the `data` block is empty.

## `WorkflowDelete()`

**Request**

``` json
{
    "slice": 5,
    "app": "retailbanking",
    "class": "newcustomer",
    "name": "aadhaardomestic"
}
```
where all four parameters are mandatory and uniquely identify a single workflow if it exists.

**Processing**

The calling user must have `schema` capability for the app this workflow belongs to, and must belong to the same realm as this workflow. The workflow must be inactive.

**Response**

If the call succeeds, the `data` block will be empty.

## `WorkflowList()`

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
where all parameters are optional, and the request block may be empty.

**Processing**

The caller must have `ruleset` or `root` capabilities.

```
If the user does not have root capabilities, then
    if app parameter is present then
        if the named app matches the name of one of the apps for which the user has "ruleset" rights, then
            selectedset = the workflows of that app
        else
            generate "auth" error
        endif
    else
        selectedset = the workflows of all the apps for which the user has "ruleset" rights
    endif
else
    if the app parameter is present then
        selectedset = the workflows of that app
    else
        selectedset = the workflows of all the apps in the realm
    endif
endif
```
The other parameters are all used as filters to pick the rulesets which match.

**Response**

``` json
{
    "workflows": [{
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
where the response will contain an array of workflow entries, and the fields in each entry will be picked up from the `ruleset` table.

## `WorkflowGet()`

**Request**

``` json
{
    "slice": 5,
    "app": "steeringcommittee",
    "class": "members",
    "name": "goldstatus"
}
```
where all four parameters are mandatory and they together uniquely identify a single workflow.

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
    "flowrules": "{ some JSON block }",
    "createdat": "some timestamp",
    "createdby": "sam@rulesandflows.com",
    "editedat": "some timestamp",
    "editedby": "timothy@corp.rulesandflows.com"
}
```
where the fields are all pulled out from the `ruleset` table.

## `WFinstanceNew()`

This creates a new instance of a workflow. This is called when one entity (*i.e.* one object instance) begins its journey through a workflow.

**Request**
``` json
{
    "slice": 7,
    "entityid": "0eb8da50-aece-11ee-b168-3b192f7cd2b6",
    "entity": {
        "class": "salesvoucher",
        "voucherdate": "2024-05-20T00:00:00Z",
        "branch": "belampally",
        "voucheramt": "84213"
    },
    "app": "retailsales",
    "workflow": "customeronboarding",
    "trace": 0,
    "parent": 952
}
```
where:
* `slice`: integer, specifies a realm-slice in whose context the workflow engine must operate
* `entityid`: mandatory, string, a unique ID for this specific entity instance which is about to start its workflow traversal. Note that Crux will not ensure the uniqueness of this value in its own tables -- this value is for the application code, and is supposed to help it map the entity with the workflow traversal stages it is going through.
* `entity`: a JSON object with a set of fields and values. These fields must have names defined in the workflow schema and the values are the ones which the workflow engine will use to traverse the workflow. All the fields shown above are purely examples -- they are not specs of Crux. They illustrate how a sample entity's attributes may be specified. The names of the fields, like `voucherdate`, `branch`, *etc* must match the attributes for this class. One field is mandatory and reserved: the `class`. The value of `class` here must match the value of `class` of the workflow specified. [Here are more details](BRE-Implementation#representing-one-entity) of how an entity is represented.
* `app`: the application ID to which this workflow belongs
* `workflow`: the name of the workflow where the workflow engine will start the traversal
* `trace`: optional, integer, `0` means no trace, `1` means high level trace, and `2` means detailed trace of the workflow engine's processing. If the parameter is omitted, it means the caller wants no trace (`trace = 0`).
* `parent`: optional, integer, an ID of some other workflow instance, returned from an earlier call to`WFinstanceNew()`. If the request includes this, it is indicating to Crux that this new instance is a child of an earlier instance, *i.e.* this instance is being initiated because another instance indicated that one of its steps was in fact a sub-workflow (see [the stepworkflow table](Crux-database-schema#stepworkflow-for-when-steps-are-themselves-workflows)).

**Processing**

Any authenticated user may make this call, from one of the permitted IP addresses.

The call will verify
* the entity must conform to the structure given in [this section](BRE-Implementation#representing-one-entity)
* all attributes of `entity` match the names in the schema
* no attributes are missing from `entity`
* all values of the fields in `entity` match types of the attributes as specified in the schema
* the value of `app` specified in the request matches the app ID with which this `workflow` is associated
* the workflow named has `is_active == true` and `internal == false`
* the `class` of the workflow must match that of `entity`
* there is no record in the `wfinstance` table with the same values for the tuple `(slice,app,workflow,entityid)`. One entity cannot traverse one workflow multiple times in parallel -- it's a logical inconsistency.

If any of these conditions fail, the call will return with a suitable error immediately. Else it will add two attributes to the `entity` object:
```
"step": "START",
"stepfailed": false
```
Then it will check whether all the rulesets and schema belonging to the `slice` specified in the request are loaded into the in-memory cache. If they are not present, the call will load them.

Then it will call `doMatch()` with:
* `entity`: the entity submitted in the request
* `ruleset`: a pointer to the in-cache data structure holding the workflow
* `actionset`: an empty action set data structure
* `seenruleset`: an empty array
* `trace`: integer, as supplied in the request

When `doMatch()` returns, the call will check whether `doMatch()` has returned with a critical error. If yes, then it sends an error response to the client with the appropriate details. If there is no critical error, then it will inspect the `tasks` and `properties` of the `actionset` returned. The `properties` object of `actionset` must always contain either an attribute called `done` or an attribute called `nextstep`. If neither is present, or if a third attribute is present, then the call must log a critical error and return this error in its response. If all this is ok, then it will insert records in the `wfinstance` table as per the following scheme:

* if there is an attribute `done` in `properties` of `actionset`, this means that the workflow has been traversed to its end, and nothing needs to be done. In that case, no record will be inserted in `wfinstance`.
* If there is only one name in `tasks`, then there is at this point only one step to be performed. Therefore, one record will be entered into the table, as detailed below.
* if the `actionset.tasks` contains multiple step names, then this means that these steps may be executed concurrently. In that case, multiple records will be inserted, one for each task.

New records in the `wfinstance` table will have the following values
* `instanceid`: the `entityid` from the request
* `slice`: from the request
* `app`: from the request
* `class`: from the `class` field of the ruleset being executed
* `workflow`: from the request
* `step`: the value of one of the tasks returned in the `tasks` array of `actionset`. If only one task is returned in this array, then one record will be created. If multiple tasks were returned in the `tasks` array, then the corresponding number of records will be created, one for each task.
* `nextstep`: the value of the `nextstep` attribute in the `properties` object in `actionset`. If only one task was returned in `tasks`, then the value of `nextstep` will be equal to that task name. If multiple tasks were returned, then `nextstep` will have some other name which may have no connection with the task names listed.
* `doneat`: set to `null`
* `parent`: will be set to `null`, thereby indicating that this workflow instance is not a sub-workflow of any other workflow.

It will then look up the `stepworkflow` table to see if any of the `task` values obtained from `actionset.properties.tasks` are specified in `stepworkflow`. (There could be multiple values in the `tasks` set.) The `stepworkflow` table specifies if one of the steps, say `S1`, returned by workflow `X` is itself to be executed by traversing another multi-step workflow, *e.g.* workflow `Y`. In that case, the name `Y` is specified in `stepworkflow` against step `S1`. If this is the case, then this information needs to be returned to the caller.

**Response**

If all goes well, and it is a simple case where there is just one next step to be executed, the response will be:
``` json
{
    "tasks": [ {"passportchk": 8734} ],
    "loggedat": "2025-09-04T19:05:34Z",
    "subflows": {
        "passportchk": "dopassportworkflow"
    },
    "tracedata": "{...}"
}
```
where everything is mandatory other than `subflows`, `done` and `tracedata`. The `tasks` array will have a set of objects, one per next step. In this example, there is only one next step, therefore, there is just one object. The name of the attribute of that object is `passportchk`, which is the name of the step to execute, and the value is `8734`, which is the ID of the row in `wfinstances` corresponding to this entry.
Trace data will only be present, in the form of a large JSON block, if it has been requested.

It is possible that the call returns with the indication that the workflow traversal has been completed. In this case, the response will only contain:
``` json
{
    "done": true
}
```
This parameter informs the caller that this entity has reached the last step in its workflow and there is nothing more to be done. It is rare in a real system for `WFinstanceNew()` to get a response of `"done": true`, since this call is just the start of a workflow traversal. In cases when `done = true` is being returned, `tracedata` may optionally be returned too, to indicate the matching engine's process to arrive at this conclusion.

If the workflow has thrown up a set of concurrent steps which need to be performed, the response will be of the form:

``` json
{
    "tasks": [
        {"passportchk": 8734},
        {"degreechk": 8543},
        {"updategeneralregister": 8611}
    ],
    "nextstep": "step2done",
    "loggedat": "2025-09-04T19:05:34Z",
    "subflows": {
        "passportchk": "dopassportworkflow"
    }
}
```
where everything will be mandatory and present, other than `subflows`, `done` and `tracedata`. The `nextstep` member will not be present when the `tasks` array has just one next step, and will always be present if `tasks` returns multiple steps. The `tasks` array has an ID against each next step.

The `subflows` object here is shown specifying the workflow name to call to execute the step called `passportchk`. The `subflows` block will only be present if there is a record for `passportchk` in the `stepworkflow` table. This attribute has no connection with whether `tasks` specifies one or multiple next steps.

It is expected that the application code will take note of this sub-workflow indication and will trigger a separate workflow for this entity for `dopassportworkflow` by making a separate call to `WFinstanceNew()` and using the same instance ID which it had used before.

## `WFinstanceMarkDone()`

This function will be used  by the application code to inform Crux that one of the steps in one of the active workflow instances has been completed, and the entity is now ready to move to the next step. In response, Crux will inform the application code what the next step will be.

**Request**
``` json
{
    "id": 9854,
    "entity": {
        "class": "salesvoucher",
        "voucherdate": "2024-05-20T00:00:00Z",
        "branch": "belampally",
        "voucheramt": "84213"
    },
    "step": "bankchk",
    "stepfailed": false,
    "trace": 0
}
```
where
* `id`: mandatory, an integer ID returned in the response of `WFinstanceNew()`
* `entity`: the list of attributes and values, exactly the same meaning as given in `WFinstanceNew()`. Note that the values of attributes specified here *need not match* those given in `WFinstanceNew()`, but the value of `class` *must* match.
* `step`: mandatory, the name of one of the steps returned from a previous call to `WFinstanceNew()` or `WFinstanceMarkDone()`, which has now been completed by the application code
* `stepfailed`: boolean, mandatory, indicating whether the previous step failed or succeeded
* `trace`: optional, the same explanation as for `WFinstanceNew()`

**Processing**

Any authenticated user may make this call, from one of the permitted IP addresses.

The call will first check the following:
* the `id` actually refers to a record in the `wfinstance` table
* the entity must conform to the structure given in [this section](BRE-Implementation#representing-one-entity)
* all attributes of `entity` match the names in the schema
* no attributes are missing from `entity`
* all values of `entity` match types of the attribute as specified in the schema
* the `step` given in the request matches that stored in `wfinstance`

Then the call will do the following:

```
//
// we first check to see if the previous step failed. If yes, we ask the ruleset
// what to do next -- typically expecting an alternate step or remedial step
//
if stepfailed == true then
    set entity.step = the step supplied in the request
    invoke doMatch() with
		entity = the object received
		ruleset = the ruleset name retrieved from wfinstance
		actionset and seenruleset = empty array
    if doMatch() returns a critical error then
        return with the critical error details
    endif
    if actionset.properties.done == true then
        delete the wfinstance record
        return specifying that the workflow is completed
    endif
    if actionset.tasks has more than one task then
        delete the old record from wfinstance and create fresh records, one per task
        return the full set of tasks and their record IDs
    else
        update the old record in wfinstance to set the value of "step" = the task returned
        return the task and other data in response
    endif
endif

//
// we come here knowing that the previous step didn't fail. We can now proceed
// to the next step; the previous step was successful
//
recordcount = count_of(SELECT from wfinstance with matching tuple (slice,app,workflow,entityid))
if recordcount == 1 then
    set entity.step = the step supplied in the request
    invoke doMatch() with
            entity = the object received
            ruleset = the ruleset name retrieved from wfinstance
            actionset and seenrulesets: empty

    if doMatch() returns a critical error then
        return with the critical error details
    endif
    if actionset.properties.done == true then
        delete the wfinstance record
        return specifying that the workflow is completed
    endif
    if actionset.tasks has more than one task then
        delete the old record from wfinstance and create fresh records, one per task
        return the full set of tasks and their record IDs
    else
        update the old record in wfinstance to set the value of "step" to the task returned
        return the task and other data in response
    endif
else (this means count > 1)
    //
    // at this point, we have found multiple records with the same entity ID and
    // workflow, which means they differ only in the value of "step", i.e. the last
    // step done. These records represent multiple asynchronous steps which were being
    // executed in parallel by the application on one entity as part of one workflow.
    //
    // Which of these multiple wfinstances represents my current call to MarkDone()? This can
    // be identified by matching the "step" value in the input with that in the record.
    // Other records refer to other asynchronous steps.
    //
    // When we complete one step out of a set of asynchronous steps, we log this completion
    // and see if there is a next step which we can start right away, or we need to wait for
    // other asynchronous steps to complete.
    //
    set the doneat field in the current wfinstance record to the current timestamp
    look through all the other wfinstance records which have matching tuple (slice,app,workflow,entityid)
    if all of them have doneat set      // this means they are all complete
        set entity.step = the value of "nextstep" from the current wfinstance record
        invoke doMatch() with
                entity = the object received
                ruleset = the ruleset name retrieved from wfinstance
                actionset and seenrulesets: empty
        if doMatch() returns with a critical error then
            return with error details
        endif
        if actionset.properties.done == true then
            delete all wfinstance records with tuple matching (slice,app,workflow,entityid)
            return specifying that the workflow is completed
        endif
        if actionset.tasks has more than one task then
            delete the old record from wfinstance and create fresh records, one per task
            return the full set of tasks and their record IDs
        else
            update the old record in wfinstance to set the value of "step" to the task returned
            return the task and other data in response
        endif
    else
        // we come here when our current step is one of a set of concurrent steps
        // and one or more of the other concurrent steps is yet to complete. In that
        // we have nothing else to do other than mark the current step complete and
        // return to the caller saying "We have marked it done, there is nothing more
        // to do till one more of the other concurrent steps completes. Keep walking."
        return with details of success of mark-done.
    endif
endif
```

**Response**

There are three types of responses for the three scenarios where workflow traversal is progressing correctly:
1. the current step which was done was the only step, not a member of a concurrent set, and now the workflow engine returns telling the caller the next step to be executed
1. the current step is a member of a concurrent set, and though it is done, other members of the set are still in progress, in which case the call will give a muted "ok, mark-done noted" response
1. the current step is a member of a concurrent set, and it was the last member to complete, which means that the entire concurrent set has just completed, which means that the workflow must now move to the next step. In that case, the call will return with a response indicating what is the next step or set of concurrent next steps.

In addition, there are two exception steps:
* the marking-done comes back saying that the entire workflow is now done, and the caller may deem the traversal complete
* the processing threw up a critical error, in which case the caller is in deep trouble and must scream loudly

In Case 1, the response will be very similar to the two possible responses returned by `WFinstanceNew()`, depending on whether the next step is a single step or a set of concurrent steps. If it is a single next step, then the old record in `wfinstance` is updated, therefore the `id` returned is the same as the `id` in the request. If there is a set of concurrent next steps, then a whole set of new IDs will be generated and returned.

In Case 2, the response will be of the following type:
``` json
{
    "id": 9854,
    "doneat": "2025-09-04T19:05:34Z",
}
```
where `id` is the same number which was supplied in the request. In effect, this response just acknowledges that the step has been marked done, and the `doneat` timestamp indicates the time at which the system logged this event.

In Case 3 again, there can be two types of responses, depending on whether the next step is a single step or a set of concurrent steps. New IDs will be returned.

The exception case where the workflow has completed will be indicated with a response like
``` json
{
    "done": true
}
```

The exception case where a critical error is reported will have an empty data block and a suitable error report in the messages block.

## `WFinstanceTry()`

This web service call will take parameters similar to `WFinstanceNew()` but will normally expect a `trace` parameter, and will invoke `doMatch()` internally without making any entries in the `wfinstance` table.

**Request**

``` json
{
    "slice": 7,
    "entity": {
        "class": "salesvoucher",
        "voucherdate": "2024-05-20T00:00:00Z",
        "branch": "belampally",
        "voucheramt": "84213"
    },
    "app": "retailsales",
    "workflow": "customeronboarding",
    "step": "basicchk",
    "stepfailed": false,
    "trace": 1,
}
```
where
* `slice`: integer, specifies a realm-slice in whose context the workflow engine must operate
* `entity`: a JSON object with a set of fields and values. These fields must have names defined in the workflow schema and the values are the ones which the workflow engine will use to traverse the workflow. All the fields shown above are purely examples -- they are not specs of Crux. They illustrate how a sample entity's attributes may be specified. The names of the fields, like `voucherdate`, `branch`, *etc* must match the attributes for this class. One field is mandatory and reserved: the `class`. The value of `class` here must match the value of `class` of the workflow specified. [Here are more details](BRE-Implementation#representing-one-entity) of how an entity is represented.
* `app`: the application ID to which this workflow belongs
* `workflow`: the name of the workflow where the workflow engine will start the traversal
* `step`: mandatory, the current step at which this entity is supposed to be, based on which the workflow engine is supposed to specify the next step(s)
* `stepfailed`: mandatory, either `true` or `false`
* `trace`: optional, integer, `0` means no trace, `1` means high level trace, and `2` means detailed trace of the workflow engine's processing. If the parameter is omitted, it means the caller wants no trace (`trace = 0`).

**Processing**

Any authenticated user may make this call, from one of the permitted IP addresses.

The call will verify
* the entity must conform to the structure given in [this section](BRE-Implementation#representing-one-entity)
* all attributes of `entity` match the names in the schema, and no attributes are missing
* all values of the fields in `entity` match types of the attributes as specified in the schema
* the value of `step` in the request matches one of the steps defined for this class in its schema
* the value of `app` specified in the request matches the app ID with which this `workflow` is associated
* the `class` of the workflow must match that of `entity`

If any of these conditions fail, the call will return with a suitable error immediately. Else it will check whether all the rulesets and schema belonging to the `slice` specified in the request are loaded into the in-memory cache. If they are not present, the call will load them.

Then it will call `doMatch()` with:
* `entity`: the entity submitted in the request
* `ruleset`: a pointer to the in-cache data structure holding the workflow
* `actionset`: an empty action set data structure
* `seenruleset`: an empty array
* `trace`: integer, as supplied in the request

When `doMatch()` returns, the call will check whether `doMatch()` has returned with a critical error. If yes, then it sends an error response to the client with the appropriate details. If there is no critical error, then it will inspect the `tasks` and `properties` of the `actionset` returned. The `properties` object of `actionset` must always contain either an attribute called `done` or an attribute called `nextstep`. If neither is present, or if a third attribute is present, then the call must log a critical error and return this error in its response.

It will then look up the `stepworkflow` table to see if any of the `task` values obtained from `actionset.properties.tasks` are specified in `stepworkflow`. (There could be multiple values in the `tasks` set.) The `stepworkflow` table specifies if one of the steps, say `S1`, returned by workflow `X` is itself to be executed by traversing another multi-step workflow, *e.g.* workflow `Y`. In that case, the name `Y` is specified in `stepworkflow` against step `S1`. If this is the case, then this information is returned to the caller.

**Response**

If all goes well, and it is a simple case where there is just one next step to be executed, the response will be:
``` json
{
    "tasks": [ "passportchk" ],
    "subflows": {
        "passportchk": "dopassportworkflow"
    },
    "tracedata": "{...}"
}
```
where `tasks` is mandatory. The `tasks` array will have a set of words, one per next step. In this example, there is only one next step, therefore, there is just one word. Trace data will only be present, in the form of a large JSON block, if it has been requested.

It is possible that the call returns with the indication that the workflow traversal has been completed. In this case, the response will only contain:
``` json
{
    "done": true
}
```
This parameter informs the caller that this entity has reached the last step in its workflow and there is nothing more to be done.

If the workflow has thrown up a set of concurrent steps which need to be performed, the response will be of the form:

``` json
{
    "tasks": [ "passportchk", "degreechk", "updategeneralregister" ],
    "nextstep": "step2done",
    "loggedat": "2025-09-04T19:05:34Z",
    "subflows": {
        "passportchk": "dopassportworkflow"
    }
}
```
where everything will be mandatory and present, other than `subflows`, `done` and `tracedata`. The `nextstep` member will not be present when the `tasks` array has just one next step, and will always be present if `tasks` returns multiple steps.

The `subflows` object here is shown specifying the workflow name to call to execute the step called `passportchk`. The `subflows` block will only be present if there is a record for `passportchk` in the `stepworkflow` table. This attribute has no connection with whether `tasks` specifies one or multiple next steps.

Three response structures have been described above; `tracedata` is an optional JSON block in any of these structures.

## `WFinstanceList()`

**Request**

``` json
{
    "slice": 7,
    "entityid": "0eb8da50-aece-11ee-b168-3b192f7cd2b6",
    "app": "retailsales",
    "workflow": "customeronboarding",
    "parent": 952
}
```
where all the parameters are optional.

**Processing**

The call will be open to any authenticated user from one of the whitelisted IP addresses. No specific capability is required.

It is possible that multiple parameters may be specified in the request, and there may be no record matching all those parameters. Only records which match all search parameters will be returned.

All records matching the specified parameters will be returned in the response. All records whose `parent` field specifies one of the records in the result set will also be returned, and this tree traversal will be done till all descendant nodes are included.

**Response**

``` json
{
    "wfinstances": [{
        "id": 8534,
        "entityid": "b171e684-b076-11ee-acfd-57353b1989cb",
        "slice": 21,
        "app": "retailbroking",
        "class": "billofmaterial",
        "workflow": "bomcreationintl",
        "step": "bomassembled",
        "loggedat": "2024-03-09T05:05:13Z",
        "doneat": "",
        "nextstep": "bomassembled",
        "parent": 243
    }, {
        "id": 9902,
        "entityid": "0307f664-b077-11ee-9094-fb1893e66973",
        "slice": 21,
        "app": "retailbroking",
        "class": "exportorder",
        "workflow": "orderissue",
        "step": "check1",
        "loggedat": "2024-03-03T09:25:44Z",
        "doneat": "",
        "nextstep": "check1",
    }]
}
```
where `instances` is an array of active workflow instances, with the fields having the usual meanings as defined in the `wfinstance` table.

The `parent` field will be omitted if no value has been set in a specific record. `doneat` will be empty if the step has not been marked done. The value of `nextstep` will be the same as the value of `step` for sequential steps, and may be different in case of the records of a concurrent set of steps.

A specific entity (identified by the `entityid`) may have multiple workflows concurrently active -- Crux does not enforce any kind of restriction on this.

## `WFinstanceAbort()`

**Request**
``` json
{
    "id": 853
    "entityid": "6cf3093c-b078-11ee-bc69-13755d95865a"
}
```
where **any one, but not both** of these parameters will be present.

**Processing**

The call will be open to any authenticated user from one of the whitelisted IP addresses. No specific capability is required.

All records matching the specified parameter will be deleted from `wfinstance`. All records whose `parent` field matches one of the records being deleted will also be deleted.

This call is useful when a workflow traversal needs to be aborted, either because the entity itself is being purged from the application, or because the traversal needs to be restarted for some reason with a fresh call to `WFinstanceNew()`.

**Response**

The data block in the response will be an empty block if the call is successful.

## `WFsimpleInstanceNew()`

## `WFsimpleInstanceMarkDone()`

## `WFsimpleInstanceList()`

## `WFsimpleInstanceAbort()`

## `WFsimpleInstanceGet()`

## `WFsimpleNew()`, `WFsimpleList()`, `WFsimpleGet()`, `WFsimpleDelete()`, `WFsimpleUpdate()`

