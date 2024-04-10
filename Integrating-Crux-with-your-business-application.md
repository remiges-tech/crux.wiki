There are two sides to an application's integration with Crux. One is the definition of rulesets, be they business rules for the BRE or workflows for the workflow engine. The second is the matter of calling Crux, submitting data to it, getting a response, and then acting on it.

This page will not go into details of rulesets and their schema. That's a separate subject which has been discussed in the pages which have discussed the BRE and WFE at a conceptual level. This page will focus on how an application actually uses the rules engine after the rulesets and workflows have been defined and loaded into Crux.

# A consultant, not an executive

Crux is like a consultant to the business application, not a project manager or executive. In other words, Crox does not take responsibility for *executing* anything. It only provides consultancy, or guidance, to the application about what to do and what not to do (in the case of the BRE) or about what to do next (in the case of the workflow engine).

This is a fundamental point to understand. From this point follows the following points:
* Crux does not know or care whether the application has "followed its advice" or not. It acts purely like a hands-off consultant.
* When the workflow engine is being queried, and a workflow is being traversed one step at a time, Crux does not know whether the step  which the application code says has been completed has actually been completed or not.
* Crux does not know or care if the business application traverses a workflow halfway and then gives up.
* Crux has no intelligence; it's an automaton which traverses a set of rules. These rules are submitted to it by the designer of the business application. Therefore, everything which the business application can do with the guidance of Crux can also be done by extending the application, bypassing Crux, and building into the application code the same logic and rules which the designer intended to load into Crux. Therefore, there is no fundamental computability ability which the business application gets by using Crux -- it uses Crux because many pragmatic aspects of software design and maintenance improve if you don't embed your business rules in the code.
* Crux never "does anything" by itself. It never responds to an event by itself. It never receives a notification and then triggers a workflow. (Some workflow engines do this; Crux does not.) Crux always waits for the application to receive the notification and come and tell Crux the full details of that message. Crux then responds with what the application must do to respond to the notification. So, Crux does not have "eyes and ears" with the outside world. Its only contact with the outside world is *via* the API which the business application uses to (a) tell Crux what the current context is, and (b) ask Crux what to do.

This fundamental perspective drives the business application's engagement with Crux. The model followed is the following:
1. the business application's designer loads a set of rules into Crux.
1. The application later queries Crux, giving the full context of a "case" or "situation", and asks Crux to respond with "what should be done". In the case of a workflow, the question is more specific: "We have finished Step X, what is the next step?"
1. The application *must know* what each term in Crux' response means. In other words, if Crux says "Now perform `bankverification`, then the application must know precisely how bank verification is to be done. For Crux, `bankverification` is only a word thrown up by its rulebase.
1. The application then gets busy doing what Crux said it must do.

This is the basic model in which a business application engages with Crux.

# Engaging with the Crux BRE

This section focuses on the use of Crux as a business rules engine. Even if the application only intends to engage with the workflow engine, a study of the BRE interface provides a good foundation for using the WFE.

When the BRE is being used, the application's pattern of engagement with Crux is by asking questions to Crux, *e.g.* *"I have this situation, what should I do?"* Some realistic examples:
* **Question 1**: "I have this vendor -- what volume of business should I give them?"
* **Question 2**: "I have this customer -- what discount percentage am I justified in offering them?"
* **Question 3**: "I have this customer who has some outstanding payments -- how much credit can I extend to them before I stop accepting their orders?"

## The "entity"

In these examples, each "vendor" or "customer" is a "case" or "situation" which the application presents to Crux. In the language of Crux, we call these "entities". Therefore, in the case of the customer with outstanding payments the following attributes may become a full description of the "entity":
* what is the volume of business the customer has given us in the last 12 months?
* how long have we been doing business with this customer?
* what percentage of our receivables from this customer in the last five years have had to be written off as bad debt?
* what is the total receivables outstanding against the customer's account:
    * as of date
    * as of date which are more than 30 days old
    * as of date which are more than 90 days old
* what percentage of our total business did we get from the customer in the last 12 months?

These questions offer the following insights:
* These questions are all independent of each other. None of these answers can be derived from other answers.
* All of these questions cast some light on the credit-worthiness of the customer or on our business need to indulge the customer and take some risks with the outstandings
* There is no way that Crux can know these answers -- it's a mere external consultant. Only the business application can know these answers.

The application therefore creates an "entity" object, pulls out from its databases the values of various attributes as needed to enable Crux to provide good answers, and then submits this data-laden entity to Crux. Crux works *solely* based on the details given in the entity and the rules in its rulesets. It has no independent sources of information.

When we get into rulesets and their definition (not covered here) we encounter the term "schema". A "schema" is a specification of the attributes of an entity. It may say something like this:
* A customer is an entity which can have the following attributes:
  * `percentagetotalbiz`: a numerical attribute which specifies the percentage of total business we got from this customer
  * `totaloutstandings`: a numerical attribute which specifies the total absolute receivables outstanding against this customer

And so on. It lists the exact attribute names and their types. And when the application submits an "entity" object to Crux, the attributes of this "entity" are checked against the schema.

## The "questions"

If we revisit the three example questions given above, we see that they are very specific. None of them are vague like "What should we do?" They are specific, like "What maximum discount percentage can we offer the customer?" or "What credit exposure cap must we impose on this customer account?"

Therefore, the application may have many questions which it asks about one "entity", but each question must be asked separately and must be very specific. This is where the "rulesets" come in. In Crux, the application may define different rulesets which are designed to answer different questions, even if they are about the same "entity".

Therefore, in the second of the three examples, Crux may be set up with a ruleset called "maxdiscount", which looks at various details about the "entity" and comes up with a discount limit. In the third example, Crux may be set up with another ruleset, called "creditcap", which looks at the same entity and arrives at a numerical value of the maximum credit risk the application can take with this customer.

Therefore, one can say that a ruleset in Crux is designed to answer a question about an entity.

## The "app"

Rulesets in Crux belong to an application. Crux has been designed to serve multiple applications, each with its own team of managers and operators, hence the "app" or application in Crux defines a namespace for rulesets and allows multiple teams to use Crux without stepping on each other's toes. The "maxcredit" ruleset under App A will be totally different from another ruleset with the same name under App B. Therefore when the application queries Crux, it must specify the "app" the ruleset belongs to.

## The "slice"

The realm-slice is another device to provide a namespace such that an application team can have different versions of their rulesets. Old versions and new versions can coexist, so that new versions of rulesets may be tested while old versions are in operational use, and so on.

All rulesets belong to one realm-slice or other. Therefore when the application code queries Crux, it must specify the "slice" to pick the ruleset from. If there is no ruleset of the given name in the realm-slice, an error is triggered.

## The query-trace feature

This feature tells Crux to generate detailed step-by-step trace information about how it is matching various rules in rulesets and building up the final result set which it returns. This is very useful to allow a rule manager to test a ruleset. She can submit a hypothetical "entity" to a ruleset or workflow and ask for a trace while Crux traverses the ruleset or workflow. This is the only way to test rulesets.

This is also one of the important situations where realm-slices are used. A realm-slice may be created by copying the rulesets from an earlier slice. Then the rulesets in the new slice may be modified and tested *ad infinitum* while the rulesets in the old slice continue to be used for business operations. The combination of the trace facility and slices makes safe and robust testing possible. The new slice becomes a sandbox environment for testing till the application code is re-configured to access the new slice for actual operations.

Application code is not expected to enable the trace feature in normal use.

## The response from the Crux BRE

The response will normally contain
* a set of tasks
* a set of properties with their values

A "task" is just a word. These words are specified in rules when defining rulesets. The meaning of a "task" is known to the application designer; they do not mean anything to Crux. Therefore, the application designer decides which words imply what processing, and design the rules accordingly to return the appropriate words from Crux. Then the application code interprets each word as per the pre-decided processing the designer had decided to associate with each word.

For instance, a call to the Crux BRE about a customer "entity" may return a "task" called "specialyearenddiscount". The application designer may have decided that Crux will have rulesets which will examine each customer entity and decide whether special year-end discounts may be offered to that customer or not. Therefore, when the application code submits a customer entity to Crux and invokes a ruleset which evaluates the discount policies for customers, then Crux may respond with a "task" called "specialyearenddiscount". This will make the application code to the appropriate things to offer this discount to this customer.

Thus, the application code may feed a thousand customer entities to this ruleset of Crux one by one, and in each case Crux will return the appropriate decision. In some cases, it will return with the "specialyearenddiscount" task, and in other cases, it will not. Therefore, the list of "tasks" is the most important language in which the Crux BRE informs the application code of its decisions. A call to the BRE returns with a set of one or more tasks.

In the language of Crux, these words are called "tasks" because they make the application code "do something". They could also have been named "decisions".

The second set is a set of properties and their values. For instance, Crux may return
``` json
    "specialdiscount": 22
```
indicating that special discount to be offered is 22%. As before, the property name `specialdiscount` does not mean anything to Crux, nor  does it process its value. This property and its value is expected to be specified as the output of a rule in a ruleset, and if Crux finds that the rule applies to the "entity" specified, the property and its value is returned. As with tasks, it is up to the application code to decide what `specialdiscount` means, how and where it is to be applied, and so on. It may even choose to ignore the property.

Therefore, properties have values, while tasks have just their names. This is the only difference between the two as far as Crux is concerned. All property values are strings, and may be interpreted as numbers or names or anything else by the application code. Property values are not numbers for Crux; Crux cannot arrive at the value `22` by performing any arithmetic. For Crux, `22` is a string.

## Some finer points

It is important to note that the business rules engine is stateless. This means that if an application submits an entity to the BRE ten times and names the same ruleset every time, the BRE will return the same set of tasks and properties. Therefore, in theory, this makes the BRE query interface a good candidate for cacheing, but in real life, rarely does an application query the BRE for the same entity and ruleset hundreds of times.

# Engaging with the Crux WFE

When an application engages with the workflow engine, it offers a "situation" or "case" to the WFE and asks *"what is the next step I need to perform?"*

The starting point is an "entity", which is very similar to that for the BRE. The "ruleset" is replaced here with "workflow". A workflow has a name by which the application refers to it. The concepts of "app" and "slice" are identical in the BRE and WFE.

The first key difference between the BRE and the WFE is that the WFE interface is not stateless. The WFE remembers where each entity was the last time it stepped through a specific workflow, and when the application code reports that the previous step is now complete, the workflow engine checks the workflow definition and responds with the next step.

Therefore, there is only one key call in the BRE API, `BREapplyRules()`. The application code can make this call any number of times specifying the same entity and the same ruleset, and the BRE will respond with the same response. But in the case of the WFE, the application code begins one entity's traversal of a workflow by making a call to `WFinstanceNew()`, and later, after each step, it returns to the WFE with the call `WFinstanceMarkDone()` to inform the WFE that the previous step may be marked as "done". In response, the WFE responds with the next step for the entity to execute.

The second key difference relates to concurrent steps. In the case of the BRE, when a query response contains a set of five tasks, the application is permitted to process those in any manner it sees fit. In some sense, the BRE does not distinguish between a response with one task and a response with five. But in the case of the WFE, there is a temporal aspect to the semantics. When the WFE responds with one next step, it means that the entity must traverse that step and nothing else, and then revert to the WFE with a call to `WFinstanceMarkDone()`. But when the WFE response contains a set of steps, then the entity is free to execute all of them in any order it sees fit, but the WFE will not disclose to the application code what is to be done next till all of the steps are completed. Therefore, a response with a set of steps is treated as a *concurrent set of steps*, which may be executed asynchronously, but which must all complete before the next step in the workflow may be attempted. The WFE remembers and tracks the set of concurrent steps, and informs the application code of the next step only when the full set is complete.

So, if an application queries the WFE thrice, the request-response exchange may be:
```
   WFinstanceNew()-->StepA
   WFinstanceMarkDone(StepA) --> StepB
   WfinstanceMarkDone(StepB) --> StepC
```
the application code is expected to first execute Step A, then Step B, then Step C. But in some cases, the WFE may respond with a *concurrent set of steps* in the form of `(StepB1, StepB2, StepB3)` instead of just `StepB`:
```
   WFinstanceNew()-->StepA
   WFinstanceMarkDone(StepA) --> (StepB1,StepB2,StepB3)
```

In that case, the application code must report completion of `StepB1`, `StepB2` and `StepB3` in any order, but the WFE code will merely note the completion notifications in its database, without revealing what the application is supposed to do. Only when the WFE notes that all three steps have been completed and notified will it respond with `StepC`, thus allowing the application code to proceed to the next stage. So the exchange between the application code and the WFE may be:
```
   WFinstanceNew()            --> StepA
   WFinstanceMarkDone(StepA)  --> (StepB1,StepB2,StepB3)
   WFinstanceMarkDone(StepB2) --> "OK, carry on"
   WFinstanceMarkDone(StepB3) --> "OK, carry on"
   WFinstanceMarkDone(StepB1) --> StepC
```

Thus, the WFE supports the semantics of a concurrent set of steps and the idea of sequencing, which has no parallel in the BRE.

The fourth key difference is that there are no properties in a WFE response, the way there are sometimes in BRE responses.

The fifth difference is the idea of `stepfailed`. The application code may revert to the WFE saying *"The previous step which you had asked me to do failed. What should I do next?"* This is indicated by setting the attribute `stepfailed` to `true` in the `entity` before calling `WFinstanceMarkDone()`.

## Workflow tasks management

In addition to the `wfinstance` table in the Crux database that tracks the state of workflow instances, the business application also needs to maintain its own `wfinstances` table. This table serves the purpose of mapping the workflow tasks to the users who are authorized to perform them.

The `wfinstances` table in the business application database should contain the following columns:
- `wfinstanceid`: the unique identifier of the workflow instance, which matches the `id` in the Crux `wfinstance` table
- `entityid`: the unique identifier of the entity within the business application's domain
- `class`: the class of the entity undergoing the workflow
- `step`: the current step of the workflow instance
- `workflow`: the name of the workflow being executed
- `nextstep`: the next step to be performed in the workflow
- `caplist`: A JSON object specifying the capabilities required to access this task. This will include a caps field containing an array of string labels representing the necessary capabilities. For example, a task requiring both "pancheck" and "customerdata" capabilities for the "retailbanking" app might have a caplist value of `{"caps": ["pancheck, "curstomerdata"]}`

By maintaining this `wfinstances` table, the business application can query and determine the tasks that can be performed by a specific user based on their assigned capabilities. For example, when the user logs in, the application can retrieve the list of tasks available to them by matching the user's capabilities with the `caplist` field in the `wfinstances` table and show them on the application dashboard.

The business application can extend the `wfinstances` table with additional columns to store custom information and provide more context about the workflow tasks. For example, it might include a "status" column to track the progress of each task, with values like "new", "inprogress", "failed", or "completed". Other custom columns can be added based on the application's specific requirements, such as "assignee", "note", etc. They can be used to query, filter, and display relevant information in the user interface
