# Basic issues

The rulesets and schemas are going to be stored as JSON. In that case, every string needs to be checked to ensure that each string is of the type expected. For instance, timestamps need to be checked to ensure that they are actually timestamps. Integers need to be checked to ensure that they are actually integers. And overall, the whole JSON block is a string, so we need to ensure that the block is parseable as a JSON block and there are no syntax errors. For instance, the verification must detect that the block has not been truncated or otherwise corrupted.

We know that the data is stored in a JSONB block in Postgres, and Postgres will parse the JSON before storing it, but we need a JSON parser and verifier which must be our own, without depending on Postgres. And in any case, syntactically valid JSON won't tell us that the fields have the right types of data, so that part of the checking has to be done by us.

We will define a type of string value, called "CruxID". A string is a valid CruxID if it matches the regex `[a-z][a-z0-9_]*`. Note that we exclude `[A-Z]` here.

So there are three levels of basic verification necessary, otherwise we are living in fool's paradise if we jump straight to the more detailed semantic verification:
* Is the JSON block syntactically valid and complete? Are all the brace blocks closed, for instance? Is there a CRLF in the middle of an identifier?
* Are all the field names correct? The schema is supposed to have a field called `"valtype"` but does the JSON have a field called `"valtyp"` or any other field which is not expected?
* Are the values of all the fields of the expected types? For JSON, it's syntactically ok to supply an integer as a value for a field where Crux expects a boolean or a timestamp, for instance. For `enum` types, the permitted values list must be valid CruxIDs.

Another basic point: when doing the full verification of the repository contents, the data must be picked up one class at a time and all schemas and rulesets of that class verified. A partial verification is useful, and such functions must be written, but an aggregate function must be written too, which must do all the referential integrity checks and check for orphan nodes.
* **Step 1**: Schema checks.
* **Step 2**: Ruleset checks. Any ruleset which does not have a schema must trigger a failure.
* **Step 3**: Referential integrity checks, *e.g.* the check that a `thenCall` target exists. Any schema which does not have any ruleset must generate a warning.
* All these checks must be done one class at a time.

# Verification of schemas

* Each schema's `class` must be a non-empty string

## Pattern-schemas

* The pattern schema must contain at least one attribute
* `patternschema.attr.name` must have a CruxID value.
* Each `valtype` must be in the list of [supported valtypes](BRE-Implementation#representing-the-schema-of-patterns)
* The values of the `patternschema.attr.valtype` fields must be all-lower-case.
* If `valtype` is `enum`, the `vals` array, which contains the all the possible valid `enum` values, must be non-empty. All elements of `vals` must be CruxIDs.
* check that the max and min values are of the types specified (by default they are all JSON, so there's no type checking unless we do it)

## Action-schemas

* Either `tasks` or `properties` must be present and contain at least one element
* Values of the `tasks` array and attribute names in `properties` array must be CruxIDs.

# Verification of rulesets

## Basic stuff

* the `schemaid` of a rule must point to a schema record which must exist, and whose `app`, `class`, `realm` must match that of the ruleset.

## Rule-patterns

* Each `attrname` must be present in the pattern-schema
* Each `attrval` must be of the correct type given its `attrname`, as specified in the pattern-schema
* Each `op` must be in the list of [supported ops](BRE-Implementation#representing-a-rules-pattern)
* Values of `rulepattern.[*].op` must be all lower case

## Rule-actions

* The elements of `tasks` and `properties` must also be present in the `actionschema`
* Any rulesets in the `thenCall` and `elseCall` fields must actually exist
* Any entry in the `ruleactions.properties` array must have its attribute name as CruxID.
* One rule must not have both `return` and `exit`.





# Workflows only: additional schema verification

These workflow-only checks are in addition to the checks above for all schemas

* The `patternschema` must contain an attribute with name `step` and type `enum`
  * The `vals` array of valid enum values must contain a value `START`. `START` does not match a CruxID, all `enum` values must be CruxIDs, but START will be inserted anyway as a special value, and the verification will check for its presence.
* The `patternschema` must also contain an attribute with name `stepfailed` and type `bool`
* `properties` in `actionschema` must contain exactly two elements, `nextstep`and `done`
* `actionschema.tasks` must have exactly the list of values listed in `patternschema.attrs.step`, *sans* the `START` value.

# Workflows only: additional rulesets verification

These workflow-only checks are in addition to the checks above for all rulesets

* Each `rulepattern` must contain at least one `step` member. **`stepfailed` is optional.**
* `properties` must contain exactly one of `nextstep=[some non-empty string]` or `done=true` **No, it's not OR `done=true`. This `done` can be there even if `nextstep` is present. It's legal to say `nextstep=complete` and `done=true`, or `nextstep=kycdone` and `done=true`.**
* If there is exactly one string in the `tasks` array, `nextstep` must be equal to this string
* `tasks` is allowed to be empty only if `done=true` is in `properties`
