# Verification of schemas

## Pattern schemas

* The pattern schema must contain at least one attribute
* Each `valtype` must be in the list of [supported valtypes](https://github.com/remiges-tech/crux/wiki/BRE-Implementation#representing-the-schema-of-patterns)
* If `valtype` is `enum`, the `vals` array, which contains the all the possible valid `enum` values, must be non-empty

_What about the UI metadata_

## Action schemas

* Either `tasks` or `properties` must contain at least one element in the `ruleschema` for each `class`

# Verification of rulesets