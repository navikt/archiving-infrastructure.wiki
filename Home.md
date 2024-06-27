# Archiving
## Background
An user can submit information to NAV, e.g. in order to apply for a benefit (_sender inn en søknad_) or submit missing information to an previous sent in application or just a list of documents. Such a submission are sent in to NAV and archived before automatic or manual case managements. This text describes the services responsible for taking the users submissions and putting them in NAV's archive (**Joark**). 

There are three archival systems that perform the task of archiving the documents in Joark: **Soknadsmottaker**, **Soknadsarkiverer** and **Innsending-api**. The latter receives submission metadata and documents from the **FyllUt** and **Sendinn-frontend** services. Note that **Innsending-Api** in addition to what is shown in the diagram also has an external-api that currently is being used by **Sykepengesoknad-backend**. **Innsending-Api** stores metada and documents related to user submissions in its database.

![Diagram of the architecture](https://raw.githubusercontent.com/navikt/archiving-infrastructure/main/docs/arkivering.png)

## Flow
An user documents are uploaded and stored in ** Innsending-api**'s database. When the user sends in the the submission, metadata (with e.g. user identification, tema, title and list of documentids) is sent to **Soknadsmottaker** which publish the submissions metadata on the Kafka topic called submission in de diagram. If the metadata is successfully published, **Innnsending-api** sends a done message to **Soknadsmottaker** in order to cancel the submission's usernotification. **Soknadsmottaker** publish the done message to the topcis called Utkast and Oppgave in the diagram.

Soknadsmottaker will serialize the metadata data into Avro format and put it on the submission Kafka topic. It uses the schema definitions in the repo soknadarkiv-schema for this. The rationale for going though a Kafka topic is that it allows decoupling between the Joark archive and systems that the user interacts with. Thus Joark can be down without preventing the user from sending their documents in. The documents that the user sends in can potentially be quite large, which Kafka is not suited for handling. Thus, only the metadata is put on the Kafka topic, while the documents' files themselves are temporarly stored in the **Innsending-api**'s database.

**Soknadsarkiverer** subscribe to the submission topic.  Based on the metadata's documentids the documents are fetched from **Innsending-api**. Note that each document in **Innsending-api** might consist of multiple PDF-files. These files are merged to one file and returned to **Soknadsarkiverer**. It will then send the documents and metadata to Joark through a `POST` request. If this succeeds, it will publish a success message on the messages topic.  Should Soknadsarkiverer fail to perform any of its tasks, it will retry multiple times with increasing delay. If it is unable to archive after a certain amount of tries, it will publish a archiving failed message on the message topic. Submissions that has failed to be archived, will have to be manually inspected. The **Innsending-admin** application (not shown in diagram) can be used to initiated re-try.

The three applications (Soknadsmottaker, Soknadsarkiverer and Soknadsfillager) that take care of archiving an application to Joark are thus the core of the archiving system. In addition, there are also end-to-end and load tests.

There are four Kafka topics in use by the system. When calling Soknadsmottaker, it will use the `innsendingId` field as a unique key, and use it to connect the various Kafka events on the different topics together.
1. **Input topic**: Whenever Soknadsmottaker receives a `POST` request, it will put this data as an event on this topic. Soknadsarkiverer is the consumer. This is the communication channel between the two applications.
2. **Processing Event Log**: Soknadsarkiverer is internally driven by a Processing Event Log. When Soknadsarkiverer receives an event on the input topic, it will create a `RECEIVED` event on the Processing Event Log. This will trigger its internal engine to schedule a task that will begin to process the event. Only a few tasks can be processed at the same time, thus creating a buffer so that the systems are not flooded with requests. When a task begins, a `STARTED` event is created on the Processing Event Log. Upon any errors in the processing, Soknadsarkiverer will reattempt several times, waiting longer and longer between the tries. If Soknadsarkiverer succeeds in fetching data from Soknadsfillager and sending it to the archive, it will create a `ARCHIVED` event on the Processing Event Log. When seeing that event, it will call Soknadsfillager to delete the files from its storage. When that succeeds, it will create a `FINISHED` event on the Processing Event Log, and the processing is considered finished. If it is unable to send to the archive after several attempts, it will give up and create a `FAILED` event on the Processing Event Log.
3. **Metrics topic**: Both Soknadsarkiverer and Soknadsmottaker will publish metrics to this topic, with data of how long time operations take. The load tests prints out the events from this topics, but it is no longer functionally in use.
4. **Message topic**: Soknadsarkiverer will publish events to this topic during processing. This topic was being used by the now decommissioned Admin App, but there are now no longer any functional consumers of it.

![UML diagram of the flow](https://raw.githubusercontent.com/navikt/archiving-infrastructure/master/docs/uml.png)

## Components and repos
The archival systems are spread over three applications and an additional three repos.

Applications:
* [Soknadsfillager](https://github.com/navikt/soknadsfillager) - stores the users documents in a database for later retrieval.
* [Soknadsmottaker](https://github.com/navikt/soknadsmottaker) - puts events on a Kafka topic.
* [Soknadsarkiverer](https://github.com/navikt/soknadsarkiverer) - reads events from the Kafka topic, retrieves the files from Soknadsfillager and sends it all to Joark.

Other repos:
* [soknadarkiv-schema](https://github.com/navikt/soknadarkiv-schema) - Avro schema definitions for the Kafka messages.
* [archiving-infrastructure](https://github.com/navikt/archiving-infrastructure) - scripts and Docker configuration to start all applications and their dependencies locally in Docker. Also contains end-to-end and load tests of the whole system, as well as a mock application that acts as a stand in for Joark, for use during testing.
* [arkiv-mock](https://github.com/navikt/arkiv-mock) - A mock of the archive (Joark), that is used by the end-to-end and load tests.

## Running locally
The entire system can be run locally. The easiest way is to use Docker. Check out all the above mentioned repositories in the same directory and follow the instructions in each repository for how to build it. The entire system can then be started from the scripts in archiving-infrastructure. See [its documentation](https://github.com/navikt/archiving-infrastructure) for more details.

## Configure topics in preprod and prod
In order to define new or change a kafka topics run the command:
* kubectl apply -f <topic-configuration-and-acl.json>

PS. Note that it is NOT possible to change the number of partitions on an existing topic. 

See https://github.com/navikt/soknadarkiv-schema/tree/main/topicconfig for examples of *_v2.json configuration files that can be used.

In order to list configuration of an existing topic, e.g. privat-soknadinnsending-v2-dev:
* kubectl describe topic privat-soknadinnsending-v2-dev -n team-soknad

## Procedure for changing topic versions
If it is neccessary to change topics used by soknadsmottaker/soknadsarkiverer, follow these steps:
1. Configure the new topics using the commands listed in previous chapter
2. Update relevant topics in soknadsmottaker
3. Observe using the logs that new applications are published to the new topic, and that soknadsarkiverer no longer receives applications on the old topic.
4. Re-deploy soknadsarkiverer (still using the old topics) in order to check that all published applications are received and archived.
5. Update soknadsarkiverer configuration with the new topics. Remember to update groupId to reflect the update.

6 Deploy soknadsarkiverer and observe using the logs that applications published by soknadsmottaker on the new topic are received and archived. 