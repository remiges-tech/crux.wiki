# Algorithms and data structures for the flow engine

This page is best understood only after studying [[BRE Implementation|BRE-Implementation]].

Here too, we need a rules schema, rulesets and a matching engine.

## Rules schema

In the BRE, each rules schema has two parts: the pattern schema and the action schema. Each `rulesschema` block is tagged with a `class` attribute, specifying which class the schema applies to. There is one rules schema for each class of entities.

Conceptually, we have workflow processes in a workflow engine. So, each ruleset in the rulebase defines a process.

The pattern schema specification is identical here to that used in the BRE. 

In a workflow engine, the action schema will specify an enumerated list of steps which the rulesets may return. Rules may also return one or two properties. There are only two specific properties which are allowed, and in fact are mandatory, in all workflow schema.

Given this, the rule schema for the WFE may look like this:

``` json
"ruleschema": {
    "class": "retailcustomer",
    "patternschema": {
        "attr": [{
            "name": "step",
            "type": "enum",
            "vals": [ "START", "initialdoc", "aadhaarcheck", "creditbureauchk", "panchk", "bankdetails", "referencechk", "stage2done", "complete" ],
            "descr": "Current step completed"
        },{
            "name": "stepfailed",
            "type": "bool",
            "descr": "Has the last step failed or succeeded"
        },{
            "name": "accttype",
            "type": "enum",
            "vals": [ "savings", "current", "recurring", "fixeddeposit", "ppf" ],
            "descr": "Type of account"
        },{
            "name": "acctholdertype",
            "type": "enum",
            "vals": [ "individual", "joint", "corporate", "hinduundivided", "partnership" ],
            "descr": "Category of account holder"
        },{
            "name": "branchtype",
            "type": "enum",
            "vals": [ "urban", "semirural", "rural" ],
            "descr": "The type of branch where the account is being opened"
        },{
            "name": "branchcode",
            "type": "str",
            "descr": "The branch code, specified in the standard 13-char format used in Middle Earth"
        },{
            "name": "refererquality",
            "type": "int",
            "valmin": 0,
            "valmax": 5,
            "descr": "An integer indicating the credibility of the referer, 0 being lowest, 5 being totally trustworthy"
        },{
            "name": "districtcode",
            "type": "int",
            "descr": "Two-character district code from the master table of districts"
        }]
    }
    "actionschema": {
        "tasks": [ "initialdoc", "aadhaarcheck", "creditbureauchk", "panchk", "bankdetails", "referencechk", "stage2done", "complete" ],
        "properties": [ "nextstep", "done" ]
    }
}
```
In the example above:
* `class` refers to the workflow process (please see explanation above)
* `patternschema` remains unchanged in semantics from that of the business rules engine, but there are the following new attributes always present, and are used by the rule engine to guide the flow of the workflow from one step to the next:
  * `step`: The list of possible values of this attribute is set (by the rule manager layer of Crux) to the exact same set as given in `tasks` plus an additional value, `START`. The matching engine will look at all the other attributes, the current step the process is at, and will attempt to come up with a specification of the next step (or set of concurrent steps) to execute. That's the entire *raison d'etre* for a workflow engine.
  * `stepfailed`: always added by the rule manager to every schema, and always of type `boolean`.
* `actionschema` has two fields, `tasks` and `properties`, which basically mean the same things which they mean in the BRE schema.
  * Each word in the `tasks` array is an ID of a step in the workflow. So, the array lists all the valid steps which the flow engine may return after matching an entity with the rules. The sequence of words in the `tasks` array is irrelevant; treat it as a set, not an array. A word cannot have spaces or special characters, and is case-insensitive. The outer layers which allow users to maintain schema will forcibly convert all letters to lower-case.
  * the `properties` list will always have exactly two properties: `nextstep` and `done`.
      * `nextstep`: The WFE outer layer returns the ID of the next step in the `nextstep` property in each query response from the engine. `nextstep` will always have a value equal to one of the step IDs in `actionschema.tasks` list.
      * `done`: Each ruleset is supposed to have at least one rule which sets `done=true` when it wishes to indicate to the client that this process flow is complete, and after this, the client must not query the WFE any more, asking for further steps.

The example above attempts to illustrate what a workflow may incorporate when a customer is applying to open a bank account and the workflow engine is guiding the processing centre about the sequence of steps to follow to complete the applicant's KYC (Know Your Customer) process. In this example, the workflow steps will be decided based on the following parameters of the application:
* `accttype`: whether the account being opened is a current account, a savings account, *etc*
* `acctholdertype`: whether the applicant is an individual, a Hindu Undivided Family, an incorporated company, a partnership firm, *etc*
* `branchtype`: whether the branch is in an urban area, a semi-rural area or a rural area -- customer assessment norms may be relaxed or done quite differently for rural and urban areas
* `branchcode`: an integer code which has been assigned for each branch. With this attribute, it is possible to define patterns which match specific branches
* `refererquality`: an integer which, it is assumed, will have a higher value if the quality of the referer is higher in the bank's eyes
* `districtcode`: an integer uniquely identifying the district where the applicant is located; customer KYC norms may differ from district to district

This set of six attributes of each account opening application can form a solid foundation to define a rich set of rules of how the KYC process will proceed. As per the schema, the KYC process can nagivate through one or more of the following steps:
* `initialdoc`: initial documentation step
* `aadhaarcheck`: the Aadhaar identity check, applicable to all Indian resident individuals
* `creditbureauchk`: a check of credit rating from a credit bureau
* `panchk`: a verification of the PAN issued by the Indian income tax authorities
* `bankdetails`: a verification of an existing bank account which the applicant has
* `referencechk`: a verification of the reference given about the applicant by an existing customer of the bank
* `stage2done`: an aggregator step ID to indicate when a set of concurrent steps are completed
* `complete`: the step which the process reaches upon completion, irrespective of the intermediate sequence of steps


## Specifying the workflow for a process

What is called a ruleset in the context of the business rules engine is called a workflow in the context of the workflow engine. A workflow in  Crux defines the steps to be followed to execute a process in the real-world context.

The following is a hyopthetical set of rules for the workflow `prioritylending` for entities of class `retailcustomer`.
``` json
"ruleset": {
    "ver": 4,
    "class": "retailcustomer",
    "setname": "prioritylending",
    "rules": [{
        "rulepattern": {
            "attrs": [{
                "attr": "step",
                "op": "eq",
                "val": "initialdoc"
            },{
                "attr": "branchtype",
                "op": "eq",
                "val": "rural",
            },{
                "attr": "accttype",
                "op": "eq",
                "val": "savings"
            }]
        },
        "ruleactions": {
            "tasks": [ "aadhaarchk" ],
            "properties": [{ "nextstep", "aadhaarchk" }],
            "exit": true
        }
    },{
        "rulepattern": {
            "attrs": [{
                "attr": "step",
                "op": "eq",
                "val": "initialdoc"
            },{
                "attr": "branchtype",
                "op": "eq",
                "val": "semirural"
            },{
                "attr": "accttype",
                "op": "ne",
                "val": "ppf"
            }]
        },
        "ruleactions": {
            "tasks": [ "creditbureauchk", "bankdetails", "panchk" ],
            "properties": [{ "nextstep", "stage2done" }],
            "exit": true
        }
    },{
        :
        :
    }],
}
```
Each `ruleset` has a perpetually-incrementing integer attribute called `ver`. This tracks changes to the ruleset. The ruleset also has
* `class`, which names a process (see explanation above), and
* `setname`, which specifies the ruleset name
* `rules`, which is an array of rules.

In the `rules` array, each element is a rule, and a rule has two parts:
* `rulepattern` which lists various attributes to match
* a what-to-do part, which is the `ruleactions` block

The `ruleactions` block has the following members, some of which are mandatory:
* `tasks`: optional, may be empty in some rules. Specifies which step or concurrent set of steps are to be performed next in the workflow by the instance.
* `properties`: optional, but must be present and contain a property called `nextstep` if `tasks` is non-empty. This property specifies the name or label of the next step. This property is redundant in cases where the workflow engine is returning with just one next-step name in the `tasks` list, but is relevant where  multiple concurrent steps are being returned. In such a case, the value of this property tells the caller of the WFE what to specify in the `step` attribute when the WFE is called next. When the last step in a workflow is complete, `properties` will contain a property called `done`, whose value will be `"true"`.
* `return`: optional, boolean, specifies whether the matching engine will return immediately from the current workflow, omission implies `false`, implying that the matching process will continue to the next rule
* `exit`: optional, boolean, specifies whether the matching engine will return from the matching process with the current result set accumulated so far. Omission implies a value of `false`, implying fall-through to the next rule.
* `thencall`: optional, string, giving the name of a workflow to call. If this is present, and the pattern of this rule matches the instance, the matching engine does the equivalent of a subroutine call to the named workflow.
* `elsecall`: optional, string, giving the name of a workflow to call in case the pattern fails to match the instance.

## The step-workflow table

A workflow can have a step which needs to be executed by traversing its own workflow. The Crux WFE can maintain this information, and will inform its client that one of the steps it is returning in its response is in fact supposed to be executed, not as an atomic operation, but as a sequence of steps as per its own workflow. It is up to the client to execute this sub-workflow, as we colloquially refer to it.

This `step_workflow` table contains essentially three fields (plus the usual set of administrative fields):
* `class`: one of the classes against which workflow schema and rulesets have been defined
* `step`: one of the steps in the `actionschema.tasks` of the schema for this class. Note that `patternschema.step` has a similar array but also has an extra step ID called `START`. That special step is not acceptable in this column
* `workflow`: the name of a ruleset

Suppose the record contains the 3-tuple
```
("retailcustomer", "aadhaarchk", "aadhaarprocess")
```
this will mean that when any entity of class `retailcustomer` is informed that its next step in any workflow is `aadhaarchk`, then this step needs to be performed by the entity walking through the `aadhaarprocess` ruleset. This means that it must now query the WFE with 
```
class=retailcustomer, process=aadhaarprocess, step=START
```
and step through the ruleset from there, step by step, till it is told that the `aadhaarprocess` is complete. Once this is done, the client may deem that the `aadhaarchk` process of the main workflow is complete, and proceed with the next steps of the main workflow from there.

## Stepping through a workflow

The workflow engine starts its work when it receives a workflow instance ("entity") and a process name (which is a ruleset name). It steps through the rules in the process one at a time.

The workflow instance carries values of all the attributes listed in the `patternschema`. It specifies a value for `step`, which tells the workflow engine what was the step this instance has just completed. The first time that the engine is called, the entity carries the value `START` for the `step` attribute.

The `rulepattern` of a rule has an array of attributes and values, which are used for matching against the attributes of the workflow instance. The `step` attribute in the rule matches against the current step the instance has just completed before querying the WFE. The special attribute `stepfailed`, of type `bool` indicates whether the previous step failed. This is an extra facility for the workflow author to decide whether to take the flow engine along a different path and come up with a different value for the next step, depending on the success or failure of the previous one. The terms `"step": "aadhaarchk", "stepfailed": "true"` means that the last step in the workflow which was attempted was the Aadhaar identity check, and that step failed.

As the matching engine steps through rules in the workflow, optionally calling other sub-workflows, it accumulates results in a result set identical to the `actionset` instance of the business rules engine.

If the matching engine throws up a result set whose `tasks` list has a step for which there is an entry in the `step_workflow` table, then this auxilliary information too is returned to the client by the WSC outer layer.

In one or other of the calls to the WFE, the matching engine responds with a result set where the properties array will have `done=true`. This is an indication to the client that this process has been traversed till its end, and no further steps remain.