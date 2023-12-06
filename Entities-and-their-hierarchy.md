# Entities and their relationships in Crux

## The basic entities

Crux basically runs by applying an entity or a workflow instance to a set of rules. Therefore, the basic entity which allows Crux to do its processing is the **ruleset**. When used for workflow purposes, a ruleset is referred to as a **workflow**. Internally, the two are almost identical, they differ only in the interpretation of their results by the business application.

Since rulesets need to be created by administrators, they need to be given a definition of what data is needed, and of what type. Therefore, rulesets are mapped to **schemas**. Schema in Crux are conceptually similar in function to database schema. Crux maintains schema, and each ruleset maps to one schema or other. There is a one-to-N mapping from schema to ruleset.

## Management entities

These entities are sufficient to allow a BRE or WFE to do its job technically, but an additional set of entities are required to manage the system, control access, maintain order and manage change. In particular, when an engine is responsible for business rules, then it must support tools for a clean and controlled change from old rules to new without disruption.

The first entity Crux supports for its own management is a **realm**. A realm is a container with hard boundaries, and there is no overlap or flow of any kind of control or information across realms. All data, all schema, rulesets, users, their rights, *etc* apply within one realm. So, a realm is like a top-level container which holds all the information, configuration and control for one set of users to use Crux.

Within a realm, authorized **users** can perform operations. Crux supports the concept of users, but does not maintain a user list within its own database. It integrates with a compatible IMS (Identity Management System) and depends on it to handle user management and authentication. If the IMS says that a user is valid, Crux accepts it. Crux never sees the authentication credentials a user types in when she logs in, for instance -- this goes straight to the IMS. There is a one-to-N mapping from realm to users.

Within a realm, authorized users can create **apps**. An app represents a software applications. Crux supports the idea that multiple sub-groups of users within a realm will want to operate their own sets of business rules for their own applications independently of each other. Therefore, a realm may have multiple apps, and users may be granted rights to operate the system within individual apps. Rulesets and their schema belong to apps. The app therefore becomes a mechanism for delegating access rights to specific sub-groups and specific rulesets. The mappings are:
* a one-to-N mapping from realm to apps,
* a N-to-N mapping between users and apps
* a one-to-N mapping from apps to rulesets
* a one-to-N mapping from apps to schema

## Enabling controlled change management

Up to this point, the entities and their mappings allow a group of users to use Crux safely in a multi-tenant environment due to the isolation provided by **realms**. Within one group, further delegation of authority into sub-groups may be defined using **apps**. A specific collection of **rulesets** and their associated **schema** are owned by one app, thus clearly separating control, visibility and confidentiality of rules. This set of entities and their mappings will allow an organisation to operate Crux in a stable environment with departmental delegation (using **apps**) with accountability and control.

However, business rules change, and if these changes need to reflect in rulesets, there will be two requirements which cannot be catered to by the architecture above.
* parallel sets of rulesets, to allow multiple versions of the business application work with multiple collections of rulesets with slight modifications
* separate copies of rulesets to test and debug the rules while other variants are in production use

To address these needs, a new artifact is introduced, which can create separate "images" or "snapshots" of the entire collection of rulesets. This is a **realmslice**, a container to hold one full set of rulesets of a realm. When a new realm is born, it has one slice. Rulesets (and their associated schema) are created in this slice, and if nothing more is needed, the entire system can be used indefinitely this way. But when new versions of some of the existing rulesets need to be defined, either to enable multiple parallel versions of the business application to run, or to enable testing and stabilizing of new rulesets while the old ones are in use, then a new **realmslice** may be created, copying all the rulesets of an earlier one. All actual use refers to a specific **realmslice**, and therefore the production systems may continue to access the old **realmslice** while new ones may be configured to access the new one. Changes and testing can also be done safely with the new **realmslice** without disturbing production systems.

There is a one-to-N mapping from realm to realmslice. All configuration information, rulesets and schema belong to a **realmslice**, not a **realm**.

When a business application queries the BRE and asks for the rules to apply to a particular situation or entity, it does not just specify the **app** and **ruleset** to traverse. It also specifies the **realmslice**. It is possible that the `prioritylending` ruleset in the `retailbanking` app may have different rules in realmslice 5 and 12, though they have the same names. Therefore, they may return very different business rules when queried. And neither slice is disturbed by the presence of the other.

## Summary of mappings

The **realm** is the top level entity for any organisation using Crux. From that starting point:
* one-to-N mapping from **realm** to **app**
* one-to-N mapping from **realm** to **user**
* one-to-N mapping from **realm** to **realmslice**
* one-to-N mapping from **realmslice** to **schema**
* one-to-N mapping from **app** to **schema**
* one-to-N mapping from **schema** to **ruleset** or **workflow**
* N-to-N mapping between **users** and **apps** in terms of their access capabilities

All schema and therefore all rulesets belong to one or other realmslice and to one or other app. The two dimensions are orthogonal.