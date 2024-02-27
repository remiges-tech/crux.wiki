If the BRE or WFE of Crux is queried and a trace of the traversal is requested, then the structure in which the trace is reported is documented here.

## Structure header

All trace data starts with a header portion as shown.

``` json
{
    "trace": {
        "start": "some timestamp",
        "end": "some timestamp",
        "realm": "xpressfinance",
        "app": "accounts",
        "entry": {
            "id": 43,
            "setname": "intlremittance"
        },
        "tracedata": [{
            :
            :
        }]
    }
}
```
The overall trace data is in the `trace` block, and the details of the actual execution trace are in `trace.tracedata`. Everything above this point (*i.e.* above the `tracedata` object) is part of the header. This header has the following fields:
* `start`: the timestamp at which the execution started
* `end`: the timestamp at which it completed
* `realm`: the realm within which this execution took place
* `app`: the app under which the execution took place
* `entry`: the point of entry into the ruleset (for BRE) or workflow (for WFE) collection, *i.e.* the ruleset or workflow with which the traversal started
  * `id`: the unique ID of the ruleset or workflow
  * `setname`: the ruleset or workflow name

This forms the header. The actual trace data comes below it, in `tracedata`. The contents of `tracedata` depends on the trace level.

## Trace level 1

This is an example of a level 1 trace:
``` json
{
    "tracedata": [{
        "id": 43,
        "setname": "domesticremittance",
        "rules": [{
            "r": 0,
            "res": "+"
        }, {
            "r": 1,
            "res": "+"
        }, {
            "r": 2,
            "res": "+c",
            "nextset": 353
        }]
    }, {
        "id": 353,
        "setname": "domesticwired",
        "rules": [{
            "r": 0,
            "res": "+"
        }, {
            "r": 1,
            "res": "-"
        }, {
            "r": 2,
            "res": "+"
        }, {
            "r": 3,
            "res": "<"
        }]
    }, {
        "id": 43,
        "setname": "domesticremittance",
        "rules": [{
            "r": 3,
            "res": "+"
        }, {
            "r": 4,
            "res": "-"
        }, {
            "r": 5,
            "res": "-"
        }]
    }]
}
```
* The execution started with a ruleset named `domesticremittance`, ID 43.
* The individual rules in the ruleset were traversed:
  * Rule 0, the first rule, was matched, as indicated by the "+"
  * Rule 1, the second rule, was also matched
  * Rule 2, the third rule, was matched and had a `thenCall` action to another ruleset, ID 353. The status code "+c" indicates that the rule was matched and another ruleset was called from it, therefore it has to be a `thenCall` action, not an `elseCall`. And `elseCall` would have been indicated by `"res": "-c"`.
* The ruleset 353 has a name `domesticwired`, and traversal began with its first rule.
  * Rule 0 was matched
  * Rule 1 did not match
  * Rule 2 matched
  * Rule 3 reports the status code "<", which indicates that the rule matched and it had a `return` action. Therefore, the traversal exited from ruleset 353, `domesticwired`, and resumed in ruleset 43, `domesticremittance`, at rule 3, the fourth rule.
* In ruleset 43, `domesticremittance`, now:
  * rule 3 matched
  * rule 4 did not match
  * rule 5 did not match
* The trace ends, without any `return` or `exit` action, hence it is indicated that the traversal reached the end of ruleset 43.

In traces, the following notation is used:
* a rule in a ruleset is indicated by its position. The first rule in a ruleset is labelled `0`.
* the matching of the rule's pattern with the entity supplied in the call can result in a match or a failure. A match is indicated by a `+` and a mismatch by a `-`.
* If a rule matches, its action may contain tasks and properties, both of which are not reported in a level 1 trace.
* If a rule matches, it may have a `thenCall` term, which will trigger a subroutine-call to another ruleset. This is indicated by a `"res": "+c"` and the target ruleset ID is reported.
* If a rule does not match, it may have an `elseCall` term, which will trigger a subroutine-call to another ruleset. This is indicated by `"res": "-c"` marker followed by the target ruleset ID.
* If a ruleset returns to its caller using a `return` action, it is indicated by a `<` marker.
* If a ruleset exits the entire traversal with an `exit` action, it is indicated by a `<<` marker.
* If the trace ends without a `<` or `<<` marker, it indicates that the ruleset which started the traversal has reached its natural end after the last rule has been processed.

## Trace level 2

A deeper trace indicates which terms of the pattern of each rule matched and did not match, and which tasks and properties were added to the resultset after each rule. Therefore the overall structure of `tracedata` retains its flow and sequence, but there extra data now reported for each rule. A brief example of some rules from the previous Level 1 trace, now augmented to Level 2, are listed below.

In the Level 1 trace above, we had this line:
``` json
        {
            "r": 0,
            "res": "+"
        }
```
If the trace was Level 2, this may be an example of what emerges:
``` json
        {
            "r": "0",
            "res": "+",
            "tasks": [ "totempole", "smallsector"],
            "properties": [],
            "actionset": {
                "tasks": [ "priorityprofile", "totempole", "smallsector" ],
                "properties": []
            }
        }
```
In the block above, rule `0` has matched, and therefore two action terms, `totempole` and `smallsector`, have been added to the action set. No properties were found, so none were added.

After the `"res"`, `"tasks"`, and `"properties"`, there is an element which contains an object named `"actionset"`. This shows the actionset which has been accumulated after this rule matched. In this action set, we can see that three tasks are now present, `priorityprofile`, `totempole`, and `smallsector`. Presumably, only `priorityprofile` was present before, and `totempole` and `smallsector` have been added just now after the current rule. `actionset` also contains a `properties` array, which is empty. So this means that there were no properties till now, and of course none have been contributed by the current rule as we can see, therefore it remains empty.

The `res` term is a string. The `nextset` term is absent -- it would have been present if this rule resulted in a call to another ruleset.

Another fragment from the Level 1 trace:
``` json
        {
            "r": "1",
            "res": "+"
        }
```
If this were Level 2, the following may have been reported:
``` json
        {
            "r": "1",
            "res": "+",
            "tasks": [],
            "properties": [{"microfinance": "true"}],
            "actionset": 
                "tasks": [ "priorityprofile", "totempole", "smallsector" ],
                "properties": [{"microfinance": "true"}]
            }
        }
```
In this one, the rule `1` of the ruleset has matched, and the rule had no `task` terms, and one `property`. This property was added to the actionset. So, the trace tells us once again what tasks and properties the rule contributed, and the state of the final actionset. Here we see that the actionset has three tasks, `priorityprofile`, `totempole`, `smallsector`, and one property, `microfinance`.

Taking an example of a rule which failed to match:
``` json
        {
            "r": "1",
            "res": "-"
        }
```
The Level 2 output may be something like this:
``` json
        {
            "r": "1",
            "res": "-",
            "pattern": [
                { "accttype": ["savings", "eq", "savings", "+"]},
                {"acctregion": ["rural", "eq", "rural", "+"]},
                {"prioritysector": ["true", "eq", "false", "-"]}
            ]
        }
```
The block above is an example of the failure of a rule's pattern to match the entity. Therefore `res` is `-`. The reason for the match failure is given in the term-by-term matching trace in the `pattern` object. The first element is `"accttype": [ "savings", "eq", "savings", "+"]`. This indicates that there was an attribute in the entity called `accttype` whose value in the pattern was `savings` (the first element of the array), and value in the entity was also `savings` (the third element), an equal-to operation was attempted and resulted in a match, giving the result `+`. The term-level matching result is the fourth element in the array.

The second term in the pattern was `acctregion` which too matched, resulting in a `+`. 

The third term was `prioritysector`, and the value in the pattern was `true` in the pattern, `false` in the entity supplied, and the match failed. The `op` in the pattern was `eq`, as can be seen in the second element of the array. If the `op` had been `ne`, then this pair would have resulted in a match. The result of the match failure for this term is indicated by the `-`. And the failure of one term indicates the failure of the entire rule, therefore the `res` field finally indicates `-`.

Thus, Level 2 traces carry term-by-term details of both patterns and actions. Pattern terms are listed when the pattern fails to match, to indicate which term in the pattern triggered the failure. Tasks and properties are listed when the pattern matches, to indicate what is being contributed to the actionset.

This trace block does not have any `actionset` object. This is because there is no change to the actionset collected; whatever was the state before is the current state, since the rule didn't match.

# Go data structures

The JSON data structures are returned in the WSC responses, but this data comes from a call to `doMatch()`, which returns this trace data in a Go data structure. This data type is `Trace_t` shown below. All the sub-types which make a big `Trace+_t` data object are defined above it. Sub-objects of type `TraceDataRuleL2_t` and `TraceDataRuleL2Pattern_t` are only present in the data object if Level 2 trace has been generated.

``` golang
type TraceDataRuleL2Pattern_t struct {
    attr        string
    entityval   string
    op          ruleOp_t                // see wiki page "BRE-Implementation"
    ruleval     string
    match       bool
}

type ActionSet_t struct {
	Tasks      []string          
	Properties map[string]string 
}

type TraceDataRuleL2_t struct {
    pattern     []TraceDataRuleL2Pattern_t
    tasks       []string
    properties  []map[string]string
    nextset     int
    actionset   ActionSet_t
}

type ResCode_t int

const (
	Match ResCode_t = iota   // "+"
	Mismatch                 // "-"
	ThenCall                 // "+c"
	ElseCall                 // "-c"
	Return                   // "<"
	Exit                     // "<<"
)

type TraceDataRule_t struct {
    ruleno      int
    res         ResCode_t
    nextset     int
    L2data      TraceDataRuleL2_t       // will be nil for L1 trace
}

type TraceData_t struct {
    setID       int
    setName     string
    rules       []TraceDataRule_t
}

type Trace_t struct {
    start, end          time.Time
    realm, app          string
    entryRulesetID      int
    entryRulesetName    string
    tracedata           []TraceData_t
}
```