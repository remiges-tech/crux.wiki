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

``` json
{
    "tracedata": [{

    }]
}
```