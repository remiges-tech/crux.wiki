## The state table

* `id`: internally generated unique integer
* `instance`: unique ID supplied by caller in the `new()` call. The uniqueness will not be enforced by Crux.
* `workflow`: the nane or ID of the workflow ruleset which is being traversed
* `step`: the current step which the instance is at, in the workflow
* `next`: the tag or label of the next step the instance is supposed to go to **only in the case when concurrent steps have been initiated in this flow for this instance**, `null` otherwise
* `done`: boolean, will be true when a step in a concurrent step is completed
* `parent`: the `id` of the entry which fired a sub-workflow

## The API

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

### Auth set/get and config set/get calls

These will be common for BRE and WFE.