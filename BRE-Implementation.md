*(For a conceptual overview and design of Crux, see [[Conceptual Design|Conceptual-design]] if you haven't already.)*

# Algorithms and data structures for the Crux BRE

This page documents the rules engine. It does not cover the flow engine specifically, though there is almost 100% overlap in the core algorithms and data structures.

A rules engine implementation must include the following:
* **RULE SCHEMA**. A notation to specify the list of valid terms in a rule. This list will be separate for each class of entities. For instance, for items in inventory, the list of attributes may be:
  * Price
  * Full name
  * Age in stock
  * Quantity in inventory

    For vendors, the list could include:
  * Amount outstanding
  * Total value of business done  in the last financial year

* **RULES**. A notation to specify the pattern and actions of a rule.
* **THE MATCHING ENGINE**. Something which will take an entity with all its attributes, apply each rule to it, and follow the trail of rules to come up with a list of actions which will emerge.

So, if these three can be designed and then implemented, the core of a rules engine or a flow engine can be built.

## Representing the schema of patterns

If using JSON, the schema of all valid patterns may be represented in structures of this form. The final JSON data structure used in the system may not match exactly, but will match conceptually.

``` json
"patternschema": {
    "class": "inventoryitems",
    "attr": [{
        "name": "cat",
        "valtype": "enum",
        "vals": [ "textbook", "notebook", "stationery", "refbooks" ]
    },{
        "name": "mrp",
        "valtype": "float"
    },{
        "name": "fullname",
        "valtype": "str",
    },{
        "name": "ageinstock",
        "valtype": "int"
    },{
        "name": "inventoryqty",
        "valtype": "int"
    }]
}
```

In this example, the object `patternschema` is the schema for one class of entities. This schema says that for rules which work on entities of class `inventoryitems`, there are five attributes available which may be used to make patterns. Each attribute has a type. The supported types are
* boolean,
* enum types,
* integers,
* floating point numbers,
* timestamps (`ts`) and
* strings

The example above does not have any attribute of type `ts` or  `bool`, but they are supported.

Initial examples have discussed inventory items and vendors. The `patternschema` block above is for inventory items. If the schema of patterns for vendors needed to be specified, there would be a second `patternschema` with `"class": "vendors"`

While the fields in the example above are adequate from a purely functional point of view, it may be necessary to have some additional metadata to allow the building of a good UI which will allow users to manage these schema objects. So, the augmented data structure looks like this:

``` json
"patternschema": {
    "class": "inventoryitems",
    "attr": [{
        "name": "cat",
        "shortdesc": "Category of item",
        "longdesc": "Each item can belong to one of the following categories: textbooks, notebooks, stationery, or reference books.",
        "valtype": "enum",
        "vals": [ "textbook", "notebook", "stationery", "refbooks" ],
        "enumdesc": [ "Text books", "Notebooks", "Stationery and miscellaneous items", "Reference books, library books" ]
    },{
        "name": "mrp",
        "shortdesc": "Maximum retail price",
        "longdesc": "The maximum retail price of the item in INR as declared by the manufacturer."
        "valtype": "float",
        "valmax": 20000,
        "valmin": 0
    },{
        "name": "fullname",
        "shortdesc": "Full name of item",
        "longdesc": "The full human-readable name of the item. Not unique, therefore sometimes confusing.",         
        "valtype": "str",
        "lenmax": 40,
        "lenmin": 5
    },{
        "name": "ageinstock",
        "shortdesc": "Age in stock, in days",
        "longdesc": "The age in days that the oldest sample of this item has been lying in stock",
        "valtype": "int",
        "valmax": 1000,
        "valmin": 1
    },{
        "name": "inventoryqty",
        "shortdesc": "Number of items in inventory",
        "longdesc": "How many of these items are currently present in the inventory",
        "valtype": "int",
        "valmax": 10000,
        "valmin": 0
    }]
}
```

Here, the `shortdesc` and `longdesc` are useful "attributes" of each attribute, for displaying labels and help text in any UI which is displayed to the human user who manages the rules for entities of this class. The `valmax`, `valmin`, `lenmax`, `lenmin`, allow the system to enforce some sanity checks on the patterns defined in any rules for this entity.

## Specifying the schema of actions

The schema of the action section of rules is simpler than patterns. Each rule's action section will contain
* a set of zero or more words, each denoting a task,
* zero or more property names which may be used in property assignments
* additional directives like rulesets to call, or instructions to exit the matching process, *etc*, for which no schema are needed.

* An example of a task word: `invitefordiwali`
* An example of a property assignment: `discount=7`

So, the schema of the actions will just specify the valid task names and the property names for assignments.

``` json
"actionschema": {
    "class": "inventoryitems",
    "tasks": [ "invitefordiwali", "allowretailsale", "assigntotrash" ],
    "properties": [ "discount", "shipby" ],
}
```
The schema of actions above indicates that there are three tasks, any or all of which may be present in any rule for this class of entities. There are two properties which may be assigned values by any rule.

Putting the `patternschema` and `actionschema` blocks together, a better representation for the full schema for a class of entities will be:

``` json
"ruleschema": {
    "class": "inventoryitems",
    "patternschema": {
        "attr": [{
            "name": "cat",
            "valtype": "enum",
            "vals": [ "textbook", "notebook", "stationery", "refbooks" ]
        },{
            "name": "mrp",
            "valtype": "float"
        },{
            "name": "fullname",
            "valtype": "str",
        },{
            "name": "ageinstock",
            "valtype": "int"
        },{
            "name": "inventoryqty",
            "valtype": "int"
        }]
    }
    "actionschema": {
        "tasks": [ "invitefordiwali", "allowretailsale", "assigntotrash" ],
        "properties": [ "discount", "shipby" ],
    }
}
```

There will need to be one such `ruleschema` block for each class. The exact JSON structure used in the system will differ from the block above in minor and peripheral aspects, and may have additional administrative fields, but is conceptually completely accurate.

## Representing a rule's pattern

Below is an example of a pattern of a rule, which conforms to the schema example given above.

``` json
"rulepattern": [{
        "attrname": "cat",
        "op": "eq",
        "attrval": "textbook"
    },{
        "attrname": "mrp",
        "op": "ge",
        "attrval": 2000
    },{
        "attrname": "ageinstock",
        "op": "ge",
        "attrval": 90
    },{
        "attrname": "invitefordiwali",
        "op": "eq",
        "attrval": true
}]
```

If a rule has this pattern, it will match any entity which falls in the class `inventoryitems` which
* is of category `textbook`
* has MRP (max retail price) greater than INR 2,000
* has been in stock longer than 89 days 
* one of the earlier rules matched against this entity has added the task `invitefordiwali` to the action set of this entity

It is important to note that a pattern of a rule does not need to have just the attributes listed in `patternschema`. It may also include tasks listed in the `actionschema`. Each such task becomes an implicit attribute of type `bool` for this class.

For attributes which are of type `int`, `float`, `str` and `ts`, the following comparison operators are available:
* Greater than or equal to: `ge`
* Greater than: `gt`
* Less than or equal to: `le`
* Less than: `lt`
* Equal to: `eq`
* Not equal to: `ne`

Collation sequences for strings are system dependent, and will need to be standardised so that they work reliably across programming languages and Unicode strings in any language. That's an implementation issue. Our implementation of Crux will use the native collation sequence used by Golang.

For `enum` and `bool` types, only `eq` and `ne` are available. For `enum` types, the `eq` operator is like the `eq` for strings. Just see if the two words match.

## Representing a rule's action block

A rule has a set of one or more tasks, attribute-value pairs, *etc*. The following are all examples of terms in the action section of rules:
* `invitefordiwali`
* `shipby=fedex`
* `discount=7`
* `shipwithoutpo`
* `thenCall=intlbiz`

The words that identify actions, *e.g.* `invitefordiwali`, will automatically be converted to lower-case and stored in the system. Reserved instruction names will be represented as separate attributes of the block. Property assignments can include multi-word strings, *e.g.*
* `reprimand=This cannot go on any longer`

The action portion of a rule can have zero or one occurrence of a `THENCALL`, `ELSECALL`, a `RETURN`, and an `EXIT`. If it contains both a `RETURN` and an `EXIT`, then the `RETURN` will be ignored.

The action portion of a rule will have the following structure, shown here as an example:
``` json
"ruleactions": {
    "tasks": [ "christmassale", "vipsupport" ],
    "properties": [ {"shipby": "fedex"}, {"reprimand": "This has got to STOP!"} ],
    "thencall": "internationalrules",
    "elsecall": "domesticrules",
    "return": true,
    "exit": false
}
```
This example shows all six fields of `ruleactions`, but none are mandatory. However, an empty action block will be invalid; it must have *something*. The matching engine will work just fine with a rule with an empty action block, but since such a rule does not make any sense at the functional level, the rule manager will prevent the creation of such a rule.

## An entire rule

This is what an entire rule looks like:

``` json
"rule": {
    "class": "inventoryitems",
    "rulepattern": [{
        "attrname": "cat",
        "op": "eq",
        "attrval": "textbook"
    },{
        "attrname": "mrp",
        "op": "ge",
        "attrval": 5000
    }],
    "ruleactions": {
        "tasks": [ "christmassale" ],
        "properties": [ {"shipby": "fedex" } ]
    }
}
```

This structure represents one rule. The rule applies to entities of class `inventoryitems`. It has a pattern section which tries to match two attributes and an action section which throws up one task and one property assignment.

Rules are organised in sequences called **rulesets**. A ruleset has a globally unique integer `id`, an integer ID used for identifying it for tracing and debugging reasons -- it has no business use, and is not used as a foreign key anywhere. It has a `class` attribute, which specifies which class of entities the ruleset applies to. And it has a `setname`, which is unique across all rulesets for a given `class`.

An array of such structures is a set of rules, and will be traversed in the order in which the rules appear in the array. Named rulesets will be represented thus:
``` json
"ruleset": {
    "class": "inventoryitems",
    "setname": "overseaspo",
    "rules": [{
        "rulepattern": {
            :
            :
        },
        "ruleactions": {
            :
            :
        }
    }, {
        "rulepattern": {
            :
            :
        },
        "ruleactions": {
            :
            :
        }
    }]
}
```
The example above shows a ruleset named `overseaspo` for class `inventoryitems` which has two rules. This ruleset may be invoked from any other rule with the action `THENCALL=overseaspo` (or `ELSECALL=overseaspo`).

## The schema manager

The schema for each class of entities may be written by hand using a text editor. JSON or YAML files are easy to write. If the schema of one class has less than a dozen attributes, it may be short enough to edit or audit by hand. However, a tool to manage and maintain the schema eliminates typos and enforces various types of consistency, and a second-level implementation of a schema manager may also enforce authorisation policies.

A schema manager will have the following features:
* It will allow the user to create new instances of `ruleschema` and edit existing instances
* It will restrict editing or deleting of any `ruleschema` for which rulesets have been defined.
* It will ensure that there is no scope for typos in attribute names, enum values, *etc*, when defining the schema

## The rule manager

The rule manager will allow a user to manage rules. Core functionality:
* It will provide a user interface to let the user edit rules.
* It will check each rule against the schema for the class, and will not give the user the opportunity to define any rule inconsistent with the schema.
  * In the case of floats, depending on the programming language used, the rule manager may have a special role. If the schema for a particular attribute says that this attribute is a float, but the user's input (e.g. "30" instead of "30.0") defaults to an int, the rule manager may have to convert the int to a float, as the programming language may not allow a float vs. int comparison in `matchPattern()`.
* It will allow the user to move a rule up or down in the sequence, since ordering is important.
* If a rule is being defined with a `THENCALL/ELSECALL` action, then the rule manager will ensure that a ruleset with that target name exists.
* It will provide a testing facility by which sample entities may be submitted to the rule engine for testing, and the rule manager will display a full trace showing which rules were attempted to match, which rules actually matched, and how the result set of tasks and properties grew with each step. This feature will be provided without the rule editor having to make changes to existing rulesets which are in use.
* Finally, when the editing session is complete and all rulesets need to be saved, it will perform a detailed cross-validation of all rules across each other to ensure consistency. If there is any inconsistency, it will give readable explanations of the problems and not permit saving of the updates.

## The matching engine

The matching engine has a one-line job. It will take a full set of attributes of one entity, apply all the rules which apply to its class, and return with the list of tasks and properties from all the matching rules.

The operation of the engine, in a highly simplified notation, is:
```
for each rule in the ruleset do
    match the pattern of the rule with the entity
    if the pattern matches, then
        collect the tasks and properties from the rule into the actionset
        if there are any flow-control directives in the rule's action block then
            take action accordingly
        endif
    endif
endfor
At the end of the ruleset, return to the caller with the collected actionset.
```

### Matching one rule's pattern

The algorithm for the matching of one rule's pattern is shown below. Here, it is assumed that the object being matched is in `entity` and pattern of the rule being matched is in `rulepattern`. It is assumed that the matching engine may have proceeded some distance in its matching process, and may have collected zero or more tasks or properties in its `actionset`.
```
func matchPattern()
    input parameters: entity, rulepattern, actionset
    returns patternmatch: boolean

#
# In this loop we iterate through terms from our pattern array
# one by one
#
for term in rulepattern do
    #
    # We get into a loop, stepping through the attributes of this
    # entity to pull out the value of the attribute
    # we will now be matching against the patternterm we have selected
    # for this iteration of the outer loop
    #
    entityattrval = null
    for entityattr in entity.attrs do
        if entityattr.name == term.attrname then
            entityattrval = entityattr.val
        endif
    endfor

    if entityattrval == null then
        #
        # We reach here if none of the attributes in the entity
        # has a name matching the attribute in the term in the pattern array.
        # We still need to check if this pattern term matches a task
        # with which this entity has been tagged (a task that has already
        # been collected from matching a previous rule).
        #
        # So we will now cycle through the tasks in the actionset
        # to see if any of those matches this term.
        #
        for task in actionset.tasks do
            if task == term.attrname then
                #
                # Bingo! We have found a task which matches
                # the name of the attribute in the pattern term.
                #
                entityattrval = "true"
            endif
        endfor
    endif

    if entityattrval == null then
        #
        # If we reach here, it means that the task that is represented by term.attrname is
        # not present in the actionset.
        # 
        entityattrval = "false"
    endif

    case term.op in
    "eq":
        if entityattrval != term.attrval then
            return false
        endif
    "ne":
        if entityattrval == term.attrval then
            return false
        endif
    endcase
    if term.type in [ "int", "float", "ts", "str" ] then
        case term.op in
        "le":
            if entityattrval > term.attrval then
                return false
            endif
        "lt":
            if entityattrval >= term.attrval then
                return false
            endif
        "ge":
            if entityattrval < term.attrval then
                return false
            endif
        "gt":
            if entityattrval <= term.attrval then
                return false
            endif
        default:
            log error with priority = CRITICAL: "system inconsistency with BRE rule terms"
        endcase
    endif
endfor

return true
```
Note how the algorithm cycles through the `actionset` of the entity, trying to see of any of the tasks in `actionset` matches the `term`. This aspect of the matching algorithm has been discussed in [[the explanation of the idea of tasks as tags|Conceptual-design#tags]].

### Collecting the actions from one rule

If the pattern for one rule matches the entity being processed, then the tasks of that rule will need to be added to the action set for that entity. Here we assume that the result of the action-collection function will return an object of the following structure. This object will be passed as input to the action-collecting function, and a (possibly extended) object will be returned, after merging the input object with the tasks and properties from the rule just matched. The object structure will be:
``` json
"actionset": {
    "tasks": [ "dodiscount", "yearendsale" ],
    "properties": [ {"shipby": "fedex"} ],
}
```
These two fields will always be present in the object, though they may have null values initially. The `tasks` field will carry an array of strings, which will be a union set of all the tasks collected from rules matched so far. The `properties` field will carry an array of properties, which are objects containing two strings: property name and property value.

Performing a set union of tasks is straightforward. Performing a set union of property assignments requires choosing one property value when a particular property already exists in the `actionset` and the current rule-action also assigns a value to that property. In that case, the old value of the property will be overwritten by the new value. For instance, if the `actionset.properties` already contained `{ "shipby": "dhl" }` and the current ruleset's action has `{ "shipby": "fedex" }`, then the old assignment will be replaced in `actionset.properties` with the new one.

```
function collectActions()
input parameters: actionset, ruleactions
    returns actionset

actionset.tasks = actionset.tasks UNION ruleactions.tasks
actionset.properties = actionset.properties UNION ruleactions.properties

return actionset
```

### Representing one entity

The matching engine matches all the rules of a ruleset against one instance of a class, like one instance of `vendor` or `inventoryitem`. How do we represent this object instance, when the type and the fields are all dynamically determined at runtime and vary from invocation to invocation? Here is one example:
``` json
"inputentity": {
    "class": "inventoryitems",
    "cat": "refbook",
    "mrp": "1350",
    "fullname": "Advanced Level Physics 2/ed",
    "ageinstock": "20",
    "inventoryqty": "540
}
```
As this example highlights, all the values supplied are of type string, so that they may be converted from strings to their respective types later. This allows the data structure for specifying an object instance to be strongly typed and still allow attributes of all types to be captured. One more point illustrated is that **all attributes in the `patternschema` of the class must be present** in each object instance of that class.

Note the special attribute of the entity: `class`. Each and every entity must carry its `class` specification. This must match the `class` of any ruleset applied to it, and rulesets are all identified by the `class` of their schema. Therefore, `class` is a mandatory and reserved attribute.

This is the form in which the entity will be submitted to the matching engine for processing.

### `doMatch()`: the matching function

This engine will go through rules one after another, and for each rule, it will call `matchPattern()`. If `matchPattern()` returns `true`, it will call `collectActions()` to update the `actionset`

This engine will be implemented by the `doMatch()` function, which will occasionally call itself recursively. It will be called with three parameters:
* an `inputentity`, which will be matched against the ruleset
* a `slice`, which is an integer and which has been explained [here](Entities-and-their-hierarchy#enabling-controlled-change-management), [here](Crux-database-schema#realmslice-containers-for-rulesets-and-associated-data) and [here](API-For-Overall-Management#realm-slice-management)
* a `ruleset` which will be traversed by the engine
* an `actionset`, which collects tasks and properties as the ruleset is traversed
* a `seenrulesets` set, which keeps track of which rulesets have been traversed

The matching engine must ensure that it does not get stuck in an infinite loop caused by a cycle in the rulesets. Suppose rulesetA contains a `thenCall` to rulesetB, and rulesetB contains an `elseCall` to rulesetC. This is all ok. However, if rulesetC contains a `thenCall` (or `elseCall`) back to rulesetA, the engine could potentially get stuck in an infinite cycle. To detect this issue, `doMatch()` keeps track of which rulesets it has traversed, and return an error if such a cycle is detected.

The pseudocode has been written with the assumption that parameters are all pass-by-value.

So, the `doMatch()` engine will work in the following way:
```
function doMatch()
input parameters: entity, ruleset, actionset, seenrulesets
returns actionset: ActionSet, willexit: boolean, error: string (optional)

if ruleset.setname is in seenrulesets
    return actionset, false, "Critical Error: ruleset has already been traversed"
endif

seenrulesets.add(ruleset.setname)

for each rule in ruleset do
    # Initialize willexit
    willexit = false
    if matchPattern(entity, rule.rulepattern, actionset) == true then
        actionset = collectActions(actionset, rule.ruleactions)
        willexit = false
        if rule.ruleactions.thencall is not null then
            settocall = rulesets[rule.ruleactions.thencall]
            if settocall.class != entity.class then
                return actionset, false, "Critical Error: system inconsistency with BRE rule terms, attempting to call " + settocall.setname + " from " + ruleset.setname + "!"
            endif
            actionset, willexit, error = doMatch(entity, settocall, actionset, seenrulesets)
            if error is not null then
                return actionset, willexit, error
            endif
        endif
        if willexit OR rule.ruleactions.willexit then
            return actionset, true, null
        endif
        if rule.ruleactions.willreturn then
            seenrulesets.delete(ruleset.setname)
            return actionset, false, null
        endif
    else if rule.ruleactions.elsecall is not null
        settocall = rulesets[rule.ruleactions.elsecall]
        if settocall.class != entity.class then
            return actionset, false, "Critical Error: system inconsistency with BRE rule terms, attempting to call " + settocall.setname + " from " + ruleset.setname + "!"
        endif
        actionset, willexit, error = doMatch(entity, settocall, actionset, seenrulesets)
        if error is not null then
            return actionset, willexit, error
        endif
    endif
endfor

seenrulesets.delete(ruleset.setname)
return actionset, false, null

```

This matching engine will be able to traverse all rulesets, make "subroutine calls" from one ruleset to another, and finally come up with a consolidated `actionset`.

The outermost calling code which calls the outermost layer of `doMatch()` for a given entity will initialise an empty `actionset` and pass it in. After all the ruleset traversals, `doMatch()` will return with a loaded `actionset`, which will then be returned to the client of the BRE.

Since the engine is coded in Go, the Go data structures for the parameters are in https://github.com/remiges-tech/crux/blob/matching-engine/data_structures.go for reference.

## Rulesets Cache

Following types will be used to implement rulesets cache which will be used by doMatch().

```go

type realm = string
type app_t = string
type slice_t = int
type className_t = string

// stats

type rulesetStats_t map[realm_t]statsPerRealm_t

type statsPerRealm_t map[app_t]statsPerApp_t

type statsPerApp_t map[slice_t]statsPerSlice_t

type statsPerSlice_t struct {
	loadedAt 	time.Time
	BRSchema 	map[className_t]statsSchema_t	
	BRRulesets 	map[className_t][]statsRuleset_t
	WFSchema 	map[className_t]statsSchema_t
	Workflows 	map[className_t][]statsRuleset_t
}

type statsSchema_t struct {
	nChecked	int
}

type statsRuleset_t struct {
	nCalled		int
	rulesStats	[]statsRule_t
}

type statusRule_t struct {
	nMatched	int
	nFailed		int
}

// rulesets

type rulesetCache_t map[realm_t]perRealm_t

type perRealm_t map[app_t]perApp_t

type perApp_t map[slice_t]perSlice_t

type perSlice_t struct {
	loadedAt 	time.Time
	BRSchema 	map[className_t]schema_t	
	BRRulesets 	map[className_t][]Ruleset_t
	WFSchema 	map[className_t]schema_t
	Workflows 	map[className_t][]Ruleset_t
}

type schema_t struct {
	class         	string
	patternSchema 	[]patternSchema_t
	actionSchema  	actionSchema_t
	nChecked	int
}

type valType_t int 
const (
	valInt valType_t = iota
	valFloat
	valString
	valBool
	valTimestamp
	valEnum
)

type patternSchema_t struct {
	attr    	string
	valType 	valType_t
	enumVals    	map[string]struct{}
	valMin  	float64
	valMax  	float64
	lenMin  	int
	lenMax  	int
}

type actionSchema_t {
	tasks      []string
	properties []string
}

type ruleOp_t int
const (
	ruleOpEQ ruleOp = iota 	// Equal to
	ruleOpNE 		// Not equal to
	ruleOpGT 		// Greater than
	ruleOpGE 		// Greater than or equal to
	ruleOpLT 		// Less than 
	ruleOpLE 		// Less than or equal to
)

type rulePatternBlock_t struct {
	attr 	string
	op	ruleOp_t
	val	string
}

type ruleActionBlock_t struct {
	task 			[]string
	properties 		map[string]string
	thenCall, elseCall 	*BRRuleset_t
	doReturn, doExit	bool
}

type rule_t struct {
	rulePatterns 	[]rulePatternBlock_t
	ruleActions  	ruleActionBlock_t
	nMatched	int
	nFailed		int
}

type Ruleset_t struct {
	id		int
	class 		string
	name		string
	rules		[]rule_t
	nCalled		int
}

var rulesetCache rulesetCache_t

var cacheLock sync.RWMutex

var rulesetCacheStatsSince time.Time

func loadInternal(realm realm_t, app app_t, slice slice_t, brwf brwf_t) error

func purgeInternal(realm realm_t, app app_t, slice slice_t, brwf brwf_t) error

func load(realm realm_t, app app_t, slice slice_t, brwf brwf_t) error {
	cacheLock.Lock()
	defer cacheLock.Unlock()
	err := loadInternal(realm, app, slice, brwf)
	if err != nil {
		log critical and return
	}	
}

func purge(realm realm_t, app app_t, slice slice_t, brwf brwf_t) error {
	cacheLock.Lock()
	defer cacheLock.Unlock()
	cacheLock.Lock()
	defer cacheLock.Unlock()
	err := loadInternal(realm, app, slice, brwf)
	if err != nil {
		log critical and return
	}	
}

func reload(realm realm_t, app app_t, slice slice_t, brwf brwf_t) error {
	check whether realm, app, slice exist in the rulesets table
	cacheLock.Lock()
	defer cacheLock.Unlock()
	err := purgeInternal(realm, app, slice, brwf)
	if err != nil {
		log critical and return
	}	
	err := loadInternal(realm, app, slice, brwf)
	if err != nil {
		log critical and return
	}	
}


func getStats(realm realm_t, app app_t, slice slice_t) (stats rulesetStats_t, rulesetCacheStatsSince time.Time, error)

```



## Operations supported by the BRE

The details of the actual web service interface are [in this page](API-For-Business-Rules-Engine)
