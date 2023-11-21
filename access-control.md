# The authorisation model and access control

## Crux is multi-tenant

This means that Crux is designed from Day 1 to run as a shared service and maintain water-tight separation between organisations or user-groups, each of whom will have full access to manage their own Crux data.

## Of realms and applications

Crux supports the idea of **user realms**. A user is a member of one and only one realm. A realm may map onto an organisation or a user group.

Within a realm, an authorised user with sufficient rights can perform all operations which Crux supports. All data, configuration and resources used by Crux are owned by a realm. No user has rights to perform any operation across more than one realm.

There is no capability which allows a user to define a new realm in Crux. Realms are defined *via* channels other than the Crux API. (This means a command-line program will be run on a server which has direct access to the Crux data store, and will add and remove realms.)

Within a realm, Crux allows the creation of one or more "apps" or applications. Schema and rulesets belong to one or other app within a realm. No schema or rulesets can be defined in Crux unless it is tied to an app.

Some users have realm-wide access privileges, which we call "capabilities". A capability is a right to perform a certain operation. If a user is assigned a capability, she can perform the corresponding operation. Some operations are realm-wide, and others are specific to one app. Querying the BRE or WFE for business rules or stepping through a workflow are app-level capabilities. Managing capabilities of users is a realm-level capability -- a user who has this capability can grant and revoke capabilities for any user in a realm.

## Capabilities

* **`root`**: Everything which the Crux API allows any user to do will be permitted for a user with this capability. This applies to a realm.
* **`config`**: This allows the user to edit configuration parameters of the Crux instance. This applies at the realm level.
* **`auth`**: allows the user to grant and revoke capabilities for a user. Realm-level capability.
* **`app`**: allows the user to manage apps under the user's realm. Realm-level capability.
* **`schema`**: allows the user to manage the rule schema for a given app. This user will be able to define and edit the schema. This is an **app-level capability**, *i.e.* the capability will apply only for one or more apps.
* **`rules`**: allows the user to manage the rulesets for a given app. This user will be able to define and edit rules and rulesets. App-level capability.
* **`query`**: allows the user to query the rules engine, for both workflow and business rules. App-level capability.

None of the capabilities imply any other capability, they are all orthogonal to each other. Of course, in reality, any user with the `root` or `auth` capability can grant himself or herself any other capability, therefore these capabilities indirectly imply the potential to own all other capabilities.

There are no capabilities which allow a user to create other user accounts, delete user accounts, *etc*. This is because user management is not part of the functional scope of Crux. Users will need to be managed in an identity  management system and Crux will use its services.
