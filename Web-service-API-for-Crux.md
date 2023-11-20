This page includes all web service calls for Crux, including the BRE and WFE.

The BRE must support the following set of operations:
* Schema management:
  * `schemaAdd()`: add a new rule schema, for a new class
  * `schemaUpdate()`: update an existing schema
  * `schemaDelete()`: delete an existing schema
  * `schemaList()`: list all the schema for all classes
  * `schemaGet()`: get the full schema for one class, given the class name
* Ruleset management:
  * `rulesetAdd()`: add a new ruleset for a class, with one or more rules
  * `rulesetUpdate()`: update an existing ruleset
  * `rulesetDelete()`: delete a ruleset
  * `rulesetList()`: list all rulesets for a class
  * `rulesetGet()`: get the full ruleset, given the class name and the ruleset name
* Query the BRE and get the list of actions and attributes for an entity:
  * `applyRules()`: submit an entity and pull out the final set of tasks and properties. This call will fail unless the `inputentity` carries all the attributes listed in the schema of its class. This call will take a parameter `trace`, type boolean, which, if `true`, will generate a big runtime trace data structure giving full details of the run of `applyRules()`
* Rule engine management:
  * `setConfig()`: set one or more global configuration parameters of the engine
  * `getConfig()`: get values of one or more global config parameters of the engine
  * `setAuth()`: set authorization rules to allow access to the engine
  * `getAuth()`: get authorization rules which control access to the engine
  * `activate()`/`deactivate()`: takes a `realm` and activates or deactivates the BRE for that realm

The actual API specs will be on [[cruxapi|a separate page]], but the list of operations have been listed here in the typical syntax of API calls just to indicate the operations which the BRE will support. Only when we look at a complete list of operations do we see the entire scope of this system.

All the calls will take `realm` and `app` as parameters. The namespace of the objects will be divided based on this `(realm,app)` tuple.

The database will be, by default, Postgres, but can be any other RDB which supports JSON columns.

The schema CRUD calls will take a `class` as parameter. A specific schema will have a unique `(realm,app,class)` tuple in the entire system.

The CRUD calls for schema update and delete calls will supply a value of `ver` which will need to match the one in the DB. The call will return success and in the case of update, the new version, which will be one more than the one supplied in the request. The same version control will apply to rulesets.

SetConfig() and GetConfig(): we don't know what configs to set, but in principle the calls are a good idea. The configs will apply only to the corresponding `realm`.

SetAuth() and GetAuth(): we will support four capabilities: `root`, `schema`, `rules`, and `applyrules`. These capabilities will apply to a `realm`. These calls will grant or revoke access capabilities to specific users. These two calls themselves can only be called by a user with the `root` capability for that `realm`.
