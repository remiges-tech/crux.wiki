These are the database tables the Crux service uses.

These will need to be in a database which can be accessed from multiple Crux services running on multiple servers, therefore a network-wide database is required.

All timestamps will be in UTC, in case you haven't read our standards documents.

**(Shit. The "toc" tag which works in the Redmine wiki doesn't work here. And we all know that we can't click an edit button for one section of the wiki page, the way we can do with the Redmine wiki. GitHub's wiki is fuck-all.)**

## `config`: the editable configuration parameters

This table will have
* `name`: a one-word string, all caps. Mandatory, unique.
* `descr`: string, human readable description of what this attribute signifies
* `val`: string, the value of this attribute
* `ver`: 32-bit integer, will be auto-incremented by the system, starting with `1`
* `setby`: string, the user ID of the user who last set the value of this attribute. Will carry the reserved word `SYSTEM` if no human user created this entry.
* `setat`: timestamp, the timestamp in UTC of the last `setConfig()` on this attribute