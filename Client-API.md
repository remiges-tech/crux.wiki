The list of function calls the Crux client library will have. Some will make calls to the engine, others may not. All client state is maintained outside the engine, therefore, any workflow state to be maintained is done by the client library directly by storing data in a Crux-specific state table in a database.

### `new()`

This call will create a new record for a new instance in the workflow state table.

#### Request

* instance ID: string
* workflow: string, name of the workflow set with which the traversal will be started
* other administrative fields like who, which application, which module, blah blah

#### Operation

This call will create a record in the workflow state table with `step = START`, `done = false`.

#### Response

* row: integer, unique key, internally generated

### `get_next()`

This function will retrieve the current step of this workflow instance from the workflow state table, call the workflow engine, get its response, update the table, and return the response to the caller.

#### Request

* instance ID: string
* instancedata: array of struct cruxinstanceattr (defined elsewhere)
* workflow: string, as supplied in the `new()` call or as returned from a previous call to `get_next()`
* step: string, as returned from a previous call to `get_next()`
* stepsucceeded: boolean, specifying whether the current step succeeded or failed

#### Operation

This call will pull out the unique record matching the 3-tuple (instance, workflow, step) from the state table, call the workflow engine with all these parameters, get a response, write response in the state table, and return the response to the caller. 

If the response from the engine is a set of steps and a `nextstep` label, then the call will write one record in the state table for each step in the response. If the response is just a single step, then the call will update the previous record in the state table with the new data.

If one of the steps returned has an associated sub-workflow, then additional records will be created in the state table, where these sub-workflow rows will have `parent = rowid` of the parent workflow, and the parent row will have its `subflow` column updated to hold the name of the sub-workflow.

Any call to the workflow engine for the next step of any workflow may return with `END`, indicating that this flow has reached its end. If this happens, `get_next()` will need to clean up this workflow instance and return this status to the caller. At this point, three situations are possible:
* this was a single-threaded workflow, no concurrent steps were running, and this workflow is now complete. In this case, `get_next()` will clean up the record from the state table and return the appropriate responses to the caller.
* this was a sub-workflow in a family of concurrent steps and other steps are still incomplete. This can be detected by looking at the `parent` column of this instance record in the state table, then looking for other records in the table with the same instance ID and parent ID, and then checking if some of the other records have `done = false`. If yes, the code will just set `done = true` for the current row and return the appropriate response to the caller.
* this was a sub-workflow in a family of concurrent steps and all other steps of all siblings are marked `done = true`. In that case, this sub-workflow is the last of the concurrent steps to complete. The call will then delete its own row and all other sibling rows from the state table, and do an internal call to the workflow engine supplying its own instance ID, its parent's workflow ID, and the `nextstep` value from its parent as the current step. It will get the next step for the parent flow from the workflow engine, and will return this to the caller. It's possible that this call will return `END` from the workflow engine. This indicates that the parent flow too has completed. In that case, the code will iteratively check which of these three cases apply to the parent flow, and iteratively "roll up" the parent, then perhaps the grandparent, and so on, till
  * it either reaches an incomplete ancestor flow, or
  * it reaches the root of the flow tree for this instance, and that root flow is found to have reached its end.

If it reaches an incomplete ancestor flow, the workflow engine will specify what is the next step for that flow, and the code will return this to the caller. If the root of the workflow tree itself is found to have reached its end, then the code will return this state to the caller and clean up all relevant records from the state table.

#### Response

* array of step objects, each object with
  * stepname
  * sub-workflow name
* nextstep name (optional)

### `mark_done()`

This will be called whenever one **atomic** step in a set of concurrent steps is completed. This call is not needed when an instance is executing just a single step and completes that step. (In such situations, the caller will call `get_next()`)

#### Request

#### Operation

This call is needed only when an **atomic** step in a set of concurrent steps is completed.

This call will identify the record by the unique 3-tuple of (instance ID, workflow, step), and mark `done = true`. It will then look through all other records with the same instance ID (these are the records which represent other concurrent steps being performed), and see if they are all `done = true`. If yes, then this call will call the workflow engine and specify
* the current instance ID
* the current workflow name
* `step` as whatever is there in the `next` column
and when it receives the response from the engine, it will delete/update records such that finally, just one record is left for this instance, with
* instance ID as before
* workflow as before
* `step` being whatever the workflow engine returns from the query

At this point, if the workflow engine returns a set of steps and a `nextstep` label, then once again a set of records will be created for the concurrent steps, as described in `get_next()`.

#### Response

The response will either be a severe critical error if some inconsistency is found in the data records in the state table, or just a boolean indicating success.