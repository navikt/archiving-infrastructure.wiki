# Archiving
## Background
When a user applies for a benefit (_sender inn en søknad_), one or more documents are sent in to NAV. This text describes the archival systems responsible for taking the users documents and putting them in NAV's archive (**Joark**), where a case worker (_saksbehandler_) will pick it up.

The responsibility for creating the documents itself is carried out by external systems. There are three archival systems that perform the task of archiving the documents in Joark: **soknadsmottaker**, **soknadsarkiverer** and **soknadsfillager**.

![Diagram of the architecture](https://raw.githubusercontent.com/navikt/archiving-infrastructure/master/docs/arkivering.png)

## Flow
When a user wants to send in their documents, the external systems (that the user interacts with) are responsible for sending all documents to soknadsfillager through a `POST` request. Soknadsfillager will put the documents in its database. Once all documents are in soknadsfillager, the external systems must call soknadsmottaker using a `POST` request, where the request body consists of a few metadata fields.

Soknadsmottaker will serialize the given data into Avro format and put it on a Kafka topic. It uses the schema definitions in the repo soknadarkiv-schema for this. The rationale for going though a Kafka topic is that it allows decoupling between the Joark archive and systems that the user interacts with. Thus Joark can be down without preventing the user from sending their documents in. The documents that the user sends in can potentially be quite large, which Kafka is not suited for handling. Thus, only the metadata is put on the Kafka topic, while the files themselves are handled by the application soknadsfillager.

Once there is an event on the Kafka topic, soknadsarkiverer will pick it up. It will query soknadsfillager for the files belonging to the metadata through a `GET` request. It will then send the documents and data to Joark through a `POST` request. If this succeeds, it will send a `DELETE` request to soknadsfillager so that the files are removed from its database. Should soknadsarkiverer fail to perform any of its tasks, it will retry multiple times with increasing delay. If it is unable to archive after a certain amount of tries, the failing event will have to be manually inspected.

![UML diagram of the flow](https://raw.githubusercontent.com/navikt/archiving-infrastructure/master/docs/uml.png)

## Components and repos
The archival systems are spread over three applications and an additional three repos.

Applications:
* [soknadsfillager](https://github.com/navikt/soknadsfillager) - stores the users documents in a database for later retrieval.
* [soknadsmottaker](https://github.com/navikt/soknadsmottaker) - puts events on a Kafka topic.
* [soknadsarkiverer](https://github.com/navikt/soknadsarkiverer) - reads events from the Kafka topic, retrieves the files from soknadsfillager and sends it all to Joark.

Other repos:
* [soknadarkiv-schema](https://github.com/navikt/soknadarkiv-schema) - Avro schema definitions for the Kafka messages.
* [archiving-infrastructure](https://github.com/navikt/archiving-infrastructure) - scripts and Docker configuration to start all applications and their dependencies locally in Docker. Also contains end-to-end tests of the whole system.
* [joark-mock](https://github.com/navikt/joark-mock) - a small application used as a replacement for the real Joark archive during end-to-end testing.


## Running locally
The entire system can be run locally. The easiest way is to use Docker. Check out all the above mentioned repositories in the same directory and follow the instructions in each repository for how to build it. The entire system can then be started from the scripts in archiving-infrastructure. See its documentation for more details.