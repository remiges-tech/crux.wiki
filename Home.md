# Remiges Crux

Remiges Crux is both a business rules engine and a workflow engine, with its own data store for rules and workflows, a UI for rule management, and bindings for popular programming languages.

## The role of Crux

Crux plays two seemingly independent roles, building on a common grammar and semantics and with a common codebase. It acts as a business rules engine and a workflow engine.

As a business rules engine (BRE), Crux allows a complex business application to store all its business rules in the form of rulesets, and Crux evaluates the rules in these rulesets in a particular sequence to apply them to each entity the application needs to process. For example, the rules to deal with vendors may be stored in the form of rulesets, and every time the application needs to engage with a specific vendor, it can submit the vendor's details to Crux and query what rules apply to this vendor. This allows a variegated set of rules, plus exceptions, to be stored external to the application code and edited without restarting the application.

An additional semantic layer is also present in Crux, which allows it to work as workflow engine (WFE). The job of a workflow engine is to advise an application about what is the next processing step for a multi-step process, for each entity which "walks through" the process. The sequence of steps advised for one entity may differ from those applicable to another. Thus, the WFE can treat each entity separately, apply a set of rules, arrive at a conclusion of a specific sequence, and allow the application to apply highly customised workflows to different instances. For instance, in the case of a multi-step process to open a bank account, the accounting application may require a specific step of customer verification for certain classes of customers but not for others. These can be codified in the form of workflow rules with conditional flow.

Internally, Crux uses a common schema of rulesets for both BRE and WFE, with different API for the two use-cases.

The core value proposition of any rules-based BRE or WFE is to make applications more configurable, reduce the need for release cycles when business contexts demand a change of processing rules. They dramatically increase the maintainability of complex applications. They also help application management teams think in terms of rules, which are essentially declarative statements of business processes, instead of code changes to software. This increases the robustness of business processes.

## Architecture of Crux

Crux runs as a standalone service, and accesses a private data store (a relational database) for storing its configuration information, rulesets, and transition state data. A Crux deployment includes
* a server which offers the operations of the BRE and WFE as web service calls
* a data store which is used by the server
* a management interface *via* a browser-based GUI, for managing rulesets and workflows
* a thin client library in Go and Java to facilitate calls to the service

Crux can operate as a containerised service, and this is recommended for various reasons. A cluster of Crux servers can share heavy loads, provided a single shared data store is used. Accesses to the BRE do not trigger frequent database accesses. Each step of each workflow instance triggers database accesses. 

Crux allows the system managers to define schema for the entities, rules and workflows, and allows rulesets to be defined.

## Open source

Remiges Crux is the intellectual property of Remiges Technologies Pvt Ltd. It is being made available to you under the terms of the [Apache Licence 2.0](https://opensource.org/license/apache-2-0/).

We build products which we use as part of the solutions we build for our clients. We are committed to maintaining them because these are our critical assets which form our technical edge. We will be happy to offer consultancy and professional services around our products, and will be thrilled to see the larger community use our products with or without our direct participation. We welcome your queries, bug reports and pull requests.

## Remiges Technologies 

[Remiges Technologies Pvt Ltd](https://remiges.tech) ("Remiges") is a private limited company incorporated in India and controlled under the Companies Act 2013 (MCA), India. Remiges is a technology-driven software projects company whose vision is to build the world's best business applications for enterprise clients, using talent, thought and technology. Remiges views themselves as a technology leader who execute projects with a product engineering mindset, and has a strong commitment to the open source community. Our clients include India's three trading exchanges (who are among the largest trading exchanges in the world in terms of transaction volumes), some of the top ten broking houses in India, both of India's securities depositories, Fortune 500 MNC manufacturing organisations, cloud-first technology startups, and others.
