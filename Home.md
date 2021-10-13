# Archiving
## Background
When a user applies for a benefit (_sender inn en søknad_), one or more documents are sent in to NAV. This text describes the archival systems responsible for taking the users documents and putting them in NAV's archive (**Joark**), where a case worker (_saksbehandler_) will pick it up.

The responsibility for creating the documents itself is carried out by external systems. There are three archival systems that perform the task of archiving the documents in Joark: **Soknadsmottaker**, **Soknadsarkiverer** and **Soknadsfillager**.

![Diagram of the architecture](https://raw.githubusercontent.com/navikt/archiving-infrastructure/main/docs/arkivering.png)

## Flow
When a user wants to send in their documents, the external systems (that the user interacts with) are responsible for sending all documents to Soknadsfillager through a `POST` request. Soknadsfillager will put the documents in its database. Once all documents are in Soknadsfillager, the external systems must call Soknadsmottaker using a `POST` request, where the request body consists of a few metadata fields.

Soknadsmottaker will serialize the given data into Avro format and put it on a Kafka topic. It uses the schema definitions in the repo soknadarkiv-schema for this. The rationale for going though a Kafka topic is that it allows decoupling between the Joark archive and systems that the user interacts with. Thus Joark can be down without preventing the user from sending their documents in. The documents that the user sends in can potentially be quite large, which Kafka is not suited for handling. Thus, only the metadata is put on the Kafka topic, while the files themselves are handled by the application Soknadsfillager.

Once there is an event on the Kafka topic, Soknadsarkiverer will pick it up. It will query Soknadsfillager for the files belonging to the metadata through a `GET` request. It will then send the documents and data to Joark through a `POST` request. If this succeeds, it will send a `DELETE` request to Soknadsfillager so that the files are removed from its database. Should Soknadsarkiverer fail to perform any of its tasks, it will retry multiple times with increasing delay. If it is unable to archive after a certain amount of tries, the failing event will have to be manually inspected.

The three applications (Soknadsmottaker, Soknadsarkiverer and Soknadsfillager) that take care of archiving an application to Joark are thus the core of the archiving system. In addition, although they do not take part in the archiving, there is an Admin App called soknadsadmins, that will visualise the flow through the system and display an overview of events. There are also end-to-end and load tests.

There are four Kafka topics in use by the system. When calling Soknadsmottaker, it will generate a unique Key, which will be used to connect the various events on the different topics together.
1. **Input topic**: Whenever Soknadsmottaker receives a `POST` request, it will put this data as an event on this topic. Soknadsarkiverer is the consumer. This is the communication channel between the two applications.
2. **Processing Event Log**: Soknadsarkiverer is internally driven by a Processing Event Log. When Soknadsarkiverer receives an event on the input topic, it will create a `RECEIVED` event on the Processing Event Log. This will trigger its internal engine to schedule a task that will begin to process the event. Only a few tasks can be processed at the same time, thus creating a buffer so that the systems are not flooded with requests. When a task begins, a `STARTED` event is created on the Processing Event Log. Upon any errors in the processing, Soknadsarkiverer will reattempt several times, waiting longer and longer between the tries. If Soknadsarkiverer succeeds in fetching data from Soknadsfillager and sending it to the archive, it will create a `ARCHIVED` event on the Processing Event Log. When seeing that event, it will call Soknadsfillager to delete the files from its storage. When that succeeds, it will create a `FINISHED` event on the Processing Event Log, and the processing is considered finished. If it is unable to send to the archive after several attempts, it will give up and create a `FAILED` event on the Processing Event Log.
3. **Metrics topic**: Both Soknadsarkiverer and Soknadsmottaker will publish metrics to this topic, with data of how long time operations take. The purpose of this topic is twofold. Firstly to let the Admin App visualise where operations take time. Secondly, the load tests will read from this topic to know when the expected amount of messages have been processed correctly.
4. **Message topic**: Soknadsarkiverer will publish events to this topic during processing. The sole purpose of this topic is to allow the users of the Admin App to gain greater insight into what is happening in the system. Most useful, perhaps, is that on errors, the stack traces will be posed as events on the message topic, so as to allow for easier debugging in the Admin App.

![UML diagram of the flow](https://raw.githubusercontent.com/navikt/archiving-infrastructure/master/docs/uml.png)

## Components and repos
The archival systems are spread over three applications and an additional four repos.

Applications:
* [Soknadsfillager](https://github.com/navikt/soknadsfillager) - stores the users documents in a database for later retrieval.
* [Soknadsmottaker](https://github.com/navikt/soknadsmottaker) - puts events on a Kafka topic.
* [Soknadsarkiverer](https://github.com/navikt/soknadsarkiverer) - reads events from the Kafka topic, retrieves the files from Soknadsfillager and sends it all to Joark.

Other repos:
* [soknadarkiv-schema](https://github.com/navikt/soknadarkiv-schema) - Avro schema definitions for the Kafka messages.
* [archiving-infrastructure](https://github.com/navikt/archiving-infrastructure) - scripts and Docker configuration to start all applications and their dependencies locally in Docker. Also contains end-to-end and load tests of the whole system, as well as a mock application that acts as a stand in for Joark, for use during testing.
* [soknadsadmins](https://github.com/navikt/soknadsadmins) - Admin App that will visualise the flow through the system and display an overview of events. 
* [arkiv-mock](https://github.com/navikt/arkiv-mock) - A mock of the archive (Joark), that is used by the end-to-end and load tests.

## Running locally
The entire system can be run locally. The easiest way is to use Docker. Check out all the above mentioned repositories in the same directory and follow the instructions in each repository for how to build it. The entire system can then be started from the scripts in archiving-infrastructure. See [its documentation](https://github.com/navikt/archiving-infrastructure) for more details.