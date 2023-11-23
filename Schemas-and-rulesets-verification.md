# Verification of schemas

## Pattern-schemas

* Each `valtype` must be in the list of [supported valtypes](https://github.com/remiges-tech/crux/wiki/BRE-Implementation#representing-the-schema-of-patterns)
* If `valtype` is `enum`, the `vals` array, which contains the all the possible valid `enum` values, must be non-empty
* The pattern schema must contain at least one attribute
* check that the max and min values are of the types specified (by default they are all JSON, so there's no type checking)

## Action-schemas

* Either `tasks` or `properties` must contain at least one element in the `actionschema` for each `class`

# Verification of rulesets

## Rule-patterns

* Each `attrname` must be present in the pattern-schema
* Each `attrval` must be of the correct type given its `attrname`, as specified in the pattern-schema
* Each `op` must be in the list of [supported ops](https://github.com/remiges-tech/crux/wiki/BRE-Implementation#representing-a-rules-pattern)

## Rule-actions

* The elements of `tasks` and `properties` must also be present in the `actionschema`
* Any rulesets in the `thenCall` and `elseCall` fields must actually exist
* Any rulesets in the `thenCall` and `elseCall` fields must be for the same class of entities as the current ruleset










# Workflows only: additional schema verification

These workflow-only checks are in addition to the checks above for all schemas

* The `patternschema` must contain an attribute with name `step` and type `enum`
  * The `vals` array of valid enum values must contain a value `START`
* The `patternschema` must also contain an attribute with name `stepfailed` and type `bool`
* `properties` in `actionschema` must contain exactly two elements, `nextstep`and `done`

# Workflows only: additional rulesets verification

These workflow-only checks are in addition to the checks above for all rulesets

* Each `rulepattern` must contain at least one of `step` and `stepfailed`
* `properties` must contain exactly one of `nextstep=[some non-empty string]` or `done=true`
* If there is exactly one string in the `tasks` array, `nextstep` must be equal to this string
* `tasks` is allowed to be empty only if `done=true` is in `properties`
