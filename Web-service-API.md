This page includes documentation for all web service calls for Crux, including overall management, the BRE and WFE.

This page will only make sense after the following pages have been studied:
* [Crux conceptual design](Conceptual-design)
* [BRE implementation](BRE-Implementation)
* [Workflow engine implementation](Workflow-Engine-Implementation)
* The [access control model](access-control) for Crux, and for good measure
* The [Crux database schema](Crux-database-schema)

## Authentication and access control

Almost all web service calls are authenticated. The authentication token is obtained from the Identity Management System (IMS) integrated with your Crux installation. Crux checks that the token is valid, by querying the IMS.

Since all calls are authenticated, all users already operate within their own realm. All operations have their realm as an implicit outer border of their scope.

All calls which do authorisation checks will allow the call to pass through if the user has `root` capability. Therefore, this fact is not mentioned in the call details below, except for calls which require specifically only `root` capability.

# The web service calls

The list is too long to fit into one page, therefore:
* [Overall management calls](Web-service-API:-overall-management): this covers all the administrative and control calls which manage the Crux instance, manage users and access rights, set up things to allow a team to use the BRE or the workflow engine. Most of these calls require "superuser" or `root` capability.
* [Business rules engine operation](Web-service-API:-Business-Rules-Engine): this covers all the calls which a team needs to use to actually set up business rules in the BRE and then query those rules for specific entities
* [Workflow engine operation](Web-service-API:-Workflow-engine): this covers all the calls a team needs to use to define workflows and then query the workflow engine to step through a workflow
