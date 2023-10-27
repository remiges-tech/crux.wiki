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

This call will pull out the unique record matching the 3-tuple (instance, workflow,step) from the state table, call the workflow engine with all these parameters, get a response, write response in the state table, and return the response to the caller. 

If the response from the engine is a set of steps and a `nextstep` label, then the call will write one record in the state table for each step in the response. If the response is just a single step, then the call will update the previous record in the state table with the new data.

If one of the steps returned has an associated sub-workflow, then additional records will be created in the state table, where these sub-workflow rows will have `parent = rowid` of the parent workflow, and the parent row will have its `subflow` column updated to hold the name of the sub-workflow.

