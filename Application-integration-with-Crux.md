There are two sides to an application's integration with Crux. One is the definition of rulesets, be they business rules for the BRE or workflows for the workflow engine. The second is the matter of calling Crux, submitting data to it, getting a response, and then acting on it.

This page will not go into details of rulesets and their schema. That's a separate subject which has been discussed in the pages which have discussed the BRE and WFE at a conceptual level. This page will focus on how an application actually uses the rules engine after the rulesets and workflows have been defined and loaded into Crux.

# A consultant, not an executive

Crux is like a consultant to the business application, not a project manager or executive. In other words, Crox does not take responsibility for *executing* anything. It only provides consultancy, or guidance, to the application about what to do and what not to do (in the case of the BRE) or about what to do next (in the case of the workflow engine).

This is a fundamental point to understand. From this point follows the following points:
* Crux does not know or care whether the application has "followed its advice" or not. It acts purely like a hands-off consultant.
* When the workflow engine is being queried, and a workflow is being traversed one step at a time, Crux does not know whether the step  which the application code says has been completed has actually been completed or not.
* Crux does not know or care if the business application traverses a workflow halfway and then gives up.
* Crux has no intelligence; it's an automaton which traverses a set of rules. These rules are submitted to it by the designer of the business application. Therefore, everything which the business application can do with the guidance of Crux can also be done by extending the application, bypassing Crux, and building into the application code the same logic and rules which the designer intended to load into Crux. Therefore, there is no fundamental computability ability which the business application gets by using Crux -- it uses Crux because many pragmatic aspects of software design and maintenance improve if you don't embed your business rules in the code.
* Crux never "does anything" by itself. It never responds to an event by itself. It never receives a notification and then triggers a workflow. (Some workflow engines do this; Crux does not.) Crux always waits for the application to receive the notification and come and tell Crux the full details of that message. Crux then responds with what the application must do to respond to the notification. So, Crux does not have "eyes and ears" with the outside world. Its only contact with the outside world is *via* the API which the business application uses to (a) tell Crux what the current context is, and (b) ask Crux what to do.

This fundamental perspective drives the business application's engagement with Crux. The model followed is the following:
1. the business application's designer loads a set of rules into Crux.
1. The application later queries Crux, giving the full context of a "case" or "situation", and asks Crux to respond with "what should be done". In the case of a workflow, the question is more specific: "We have finished Step X, what is the next step?"
1. The application *must know* what each term in Crux' response means. In other words, if Crux says "Now perform `bankverification`, then the application must know precisely how bank verification is to be done. For Crux, `bankverification` is only a word thrown up by its rulebase.
1. The application then gets busy doing what Crux said it must do.

This is the basic model in which a business application engages with Crux.

# Engaging with the Crux BRE

When the BRE is being used, the application's pattern of engagement with Crux is by asking questions to Crux, *e.g.* *"I have this situation, what should I do?"* Some realistic examples:
* **Question 1**: "I have this vendor -- what volume of business should I give them?"
* **Question 2**: "I have this customer -- what discount percentage am I justified in offering them?"
* **Question 3**: "I have this customer who has some outstanding payments -- how much credit can I extend to them before I stop accepting their orders?"

## The "entity"

In these examples, each "vendor" or "customer" is a "case" or "situation" which the application presents to Crux. In the language of Crux, we call these "entities". Therefore, in the case of the customer with outstanding payments the following attributes may become a full description of the "entity":
* what is the volume of business the customer has given us in the last 12 months?
* how long have we been doing business with this customer?
* what percentage of our receivables from this customer in the last five years have had to be written off as bad debt?
* what is the total receivables outstanding against the customer's account:
    * as of date
    * as of date which are more than 30 days old
    * as of date which are more than 90 days old
* what percentage of our total business did we get from the customer in the last 12 months?

If these questions are to be studied carefully, many things become clear to a sharp business mind:
* These questions are all independent of each other. None of these answers can be derived from other answers.
* All of these questions cast some light on the credit-worthiness of the customer or on our business need to indulge the customer and take some risks with the outstandings
* There is no way that Crux can know these answers -- it's a mere external consultant. Only the business application can know these answers.

The application therefore creates an "entity" object, pulls out the values of various attributes as needed to enable Crux to provide good answers, and then submits this data-laden entity to Crux. Crux works *solely* based on the details given in the entity and the rules in its rulesets. It has no independent sources of information.

When we get into rulesets and their definition (not covered here) we encounter the term "schema". A "schema" is a specification of the attributes of an entity. It may say something like this:
* A customer is an entity which can have the following attributes:
  * percentagetotalbiz: a numerical attribute which specifies the percentage of total business we got from this customer
  * totaloutstandings: a numerical attribute which specifies the total absolute receivables outstanding against this customer

And so on. It lists the exact attribute names and their types. XXXXX

## The "questions"

If we revisit the three example questions given above, we see that they are very specific. None of them are vague like "What should we do?" They are specific, like "What maximum discount percentage can we offer the customer?" or "What credit exposure cap must we impose on this customer account?"

Therefore, the application may have many questions which it asks about one "entity", but each question must be asked separately. This is where the "rulesets" come in. In Crux, the application may load different rulesets which are designed to answer different questions, even if they are about the same "entity".

Therefore, in the second of the three examples, Crux may be set up with a ruleset called "maxdiscount", which looks at various details about the "entity" and comes up with a discount limit. In the third example, Crux may be set up with another ruleset, called "creditcap", which looks at the same entity and arrives at a numerical value of the maximum credit risk the application can take with this customer.

Therefore, one can say that "a ruleset in Crux is designed to answer a question" about an entity.

