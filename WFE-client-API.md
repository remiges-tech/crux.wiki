**THIS PAGE HAD BEEN CREATED TO TAKE QUICK NOTES DURING DESIGN DISCUSSIONS. THE PAGE WILL EVENTUALLY BE DELETED, AND ITS MATTER WILL BE SPREAD BETWEEN [THE WEB SERVICE CALL API PAGE](Web-service-API-for-Crux) AND [THE DATABASE SCHEMA PAGE](Crux-DB-schema).**

## The state table

* `id`: internally generated unique integer
* `instance`: unique ID supplied by caller in the `new()` call. The uniqueness will not be enforced by Crux.
* `workflow`: the nane or ID of the workflow ruleset which is being traversed
* `step`: the current step which the instance is at, in the workflow
* `next`: the tag or label of the next step the instance is supposed to go to **only in the case when concurrent steps have been initiated in this flow for this instance**, `null` otherwise
* `done`: boolean, will be true when a step in a concurrent step is completed
* `parent`: the `id` of the entry which fired a sub-workflow

## Client-side table for workflow tracking

The business application will need to have the following table to track half-complete workflows, irrespective of the use of Crux. For instance, for simple maker-checker implementations, Crux WFE is not needed. The tracking table will need:
* `when`: when was this state reached: a timestamp
* `class`: the class of objects of which one instance is being processed through the workflow, *e.g.* "country"
* `instance`: the specific instance which is being processed in the workflow, *e.g.* "USA" for the country record for US of A
* `who`: which user has performed the action which has brought this object instance to this state
* `currentstate`: the current state of the workflow, *e.g.* `pending_auth`, in case it is pending approval
* `concurrentsteps`: the set of next steps to be performed before the workflow can proceed. This will be `null` in case there is only a single step to be performed
* `nextstep`: the name of the next step to be completed
* `roles`: the list of roles whose users are allowed to perform the pending step to take the workflow forward
* `deadline`: the timestamp by which this step is supposed to be completed, as per organisational SLN
* `wfeid`: optional, workflow instance ID from the Crux WFE, only applicable in case the WFE is involved in this workflow

The list of concurrent steps to be completed cannot be tracked in a single simple field -- the completion of each of the concurrent steps will need to be tracked. So this probably needs to be a JSON field.

If there is flexibility needed for controlling whether there will be a single checker step or two steps, etc, then a configuration table may be used of the following kind:
* `class`: the name of the class, *e.g.* country, for which this configuration row applies
* `fromstep`: the step to transition from, *e.g.* `pending_approval`
* `tostep`: the step to transition to, *e.g.* `approved`
* `roles`: the list of roles who can perform this step
* `maxdelay`: the delay in days which are allowed for this transition, as per SLN

If a particular class needs just one checker step, then there will be one record in this table for that class. If there are two steps needed, then there will be two rows, two state transitions, in the table. There is no mechanism in this table to indicate that the transitions can be done in parallel.

## The web service call API

The calls are documented [in this page](Web-service-API-for-Crux).