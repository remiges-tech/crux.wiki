# The authorisation model and access control

## Crux is multi-tenant

This means that Crux is designed from Day 1 to run as a shared service and maintain water-tight separation between organisations or user-groups, each of whom will have full access to manage their own Crux data.

## Of realms and applications

Crux supports the idea of **user realms**. A user is a member of one and only one realm. A realm may map onto an organisation or a user group.

Within a realm, an authorised user with sufficient rights can perform all operations which Crux supports. All data, configuration and resources used by Crux are owned by a realm. No user has rights to perform any operation across more than one realm.

Within a realm, Crux allows the creation of one or more "apps" or applications. Schema and rulesets belong to one or other app within a realm. No schema or rulesets can be defined in Crux unless it is tied to an app.

Some users have realm-wide access privileges, which we call "capabilities". A capability is a right to perform a certain operation. If a user is assigned a capability, she can perform the corresponding operation. Some operations are realm-wide, and others are specific to one app. Querying the BRE or WFE for business rules or stepping through a workflow are app-level capabilities. Managing capabilities of users is a realm-level capability -- a user who has this capability can grant and revoke capabilities for any user in a realm.

## Capabilities

### `root`


###