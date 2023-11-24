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
The overall trace data is in the `trace` block, and the details of the actual execution trace are in `trace.tracedata`. Everything above this point is part of the header. This portion has the following fields:
* `start`: the timestamp at which the execution started
* `end`: the timestamp at which it completed
* `realm`: the realm within which this execution took place
* `app`: the app under which the execution took place
* `entry`: the point of entry into the ruleset collection, *i.e.* the ruleset with which the traversal started
  * `id`: the unique ID of the ruleset
  * `setname`: the ruleset name

This forms the header. The actual trace data comes below it, in `tracedata`. The contents of `tracedata` depends on the trace level.

## Trace level 1

This is an example of a level 1 trace:
``` json
{
    "tracedata": [{
        "id": 43,
        "setname": "domesticremittance",
        "rules": [{
            "0": "+"
        }, {
            "1": "+"
        }, {
            "2": [ "+c", 353 ]
        }]
    }, {
        "id": 353,
        "setname": "domesticwired",
        "rules": [{
            "0": "+"
        }, {
            "1": "-"
        }, {
            "2": "+"
        }, {
            "3": "<"
    }, {
        "id": 43,
        "setname": "domesticremittance",
        "rules": [{
            "3": "+"
        }, {
            "4": "-"
        }, {
            "5": "-"
    }]
}
```
* The execution started with a ruleset named `domesticremittance`, ID 43.
* The individual rules in the ruleset were traversed:
  * Rule 0, the first rule, was matched, as indicated by the "+"
  * Rule 1, the second rule, was also matched
  * Rule 2, the third rule, was matched and had a `thenCall` action to another ruleset, ID 353. The status code "+c" indicates that the rule was matched and another ruleset was called from it, therefore it has to be a `thenCall` action, not an `elseCall`.
* The ruleset 353 has a name `domesticwired`, and traversal began with its first rule.
  * Rule 0 was matched
  * Rule 1 did not match
  * Rule 2 matched
  * Rule 3 reports the status code "<", which indicates that the rule matched and it had a `return` action. Therefore, the traversal exited from ruleset 353, `domesticwired`, and resumed in ruleset 43, `domesticremittance, at rule 3, the fourth rule.
* In ruleset 43, `domesticremittance`, now:
  * rule 3 matched
  * rule 4 did not match
  * rule 5 did not match
* The trace ends, without any `return` or `exit` action, hence it is indicated that the traversal reached the end of ruleset 43.

