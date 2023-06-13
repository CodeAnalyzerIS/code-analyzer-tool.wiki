# ADR: Choosing where the Code Analyzer Tool executes

## Context
In the development of the Code Analyzer Tool, an important decision needed to be made regarding the execution environment for the tool. The C.A.T. can either be executed in a deployed backend (server/ cloud), or it could be run locally where it has direct access to the target source files. Both options offer distinct advantages and considerations that need to be evaluated.

### Option 1: Server/Cloud Execution
An advantage of this method is that it would make implementing the trigger quite easy, since you could use webhooks (e.g. Github Webhooks). Additionally, server/cloud execution provides scalability.  
A clear disadvantage is figuring out a way to access the entire target codebase. Because the C.A.T. requires all of the source files of the target repository to do its analysis you would need to somehow send over the entire codebase for each and every analysis, which would be terribly inefficiënt. Another drawback is that supporting private repositories would make it quite difficult as the C.A.T. wouldn't have access to the repository, and giving it access, while possible, seems like a bad idea considering security and user-friendliness.

### Option 2: Local/.NET Tool Execution
Running the Code Analyzer Tool as a local executable or a .NET tool provides convenience. It allows developers to easily test it out as it can execute the directly on their local machines without the need to set anything up. Another advantage is the fact that it can technically be run offline; although, the analysis data would be lost this way as it can't be sent to the backend without an internet connection. The intended way to set up the C.A.T. with this option however, would be to integrate it into the CI/CD pipeline of your repositories.  
A disadvantage of doing it this way is that the execution time is strongly dependant on the processing power of the local environment.









The Code Analyzer Tool

Run locally or deployed in the backend service?
Run in deployed backend service

How do we get the source code to analyze sent to the tool?
either sending zips containing all of the code or using git clone (which doesn't work for private repos)
zips would contain a lot of data and be possibly a hundred MB or more => not good
Run locally in pipeline (like SonarQube)

Download tool during CI/ CD and run it in the pipeline
Transfer data to service through API call



The Code Analyzer Tool requires a way to automatically trigger the analysis, because manually pushing a button every time you've made a change is tedious and not very user-friendly. We have identified two 


Research of all possible triggers: Webhook, CI/CD pipeline, ...  
- Webhook not possible for private repositories = deal breaker, => no value for Info Support.  
- setup CI/CD pipeline (in Github => use Github actions)  
    - Custom Github action => easier setup for Github end-user.  

# Architecture Decision Record: Choosing a Database Technology

## Context

We are designing a new application that requires storing and retrieving data in a scalable and performant manner. We have identified three types of database technologies that are commonly used: relational databases, document databases, and event databases.

Relational databases store data in tables with fixed schemas and enforce strict data integrity constraints. They are suitable for applications that require complex data relationships and transactions. Examples include MySQL, PostgreSQL, and Oracle.

Document databases store data in JSON-like documents and are schema-less. They are well-suited for applications that require flexible data models and scaling horizontally. Examples include MongoDB, Couchbase, and Amazon DynamoDB.

Event databases store data as a series of events, capturing every change to the data. They are suitable for applications that require auditing, event sourcing, and complex data processing. Examples include Apache Kafka, Apache Pulsar, and AWS Kinesis.
Decision

After carefully evaluating the requirements and constraints of our application, we have decided to use a document database.

## Rationale

We have chosen a document database because:

1. Our application requires a flexible data model that can evolve over time. Document databases allow us to store data in a schema-less format, which means we can add new fields or change the structure of existing documents without having to modify the database schema.

2. Our application needs to scale horizontally to handle large volumes of data and traffic. Document databases provide built-in support for sharding and replication, which enables us to distribute data across multiple servers and handle high read and write throughput.

3. Our application requires fast and efficient data retrieval. Document databases provide powerful indexing and querying capabilities that enable us to retrieve data quickly and efficiently.

4. Our application does not require complex transactions or data relationships. While relational databases excel at enforcing data integrity constraints and handling complex transactions, our application does not have such requirements. Document databases can provide sufficient consistency and durability guarantees for our use case.

## Consequences

By choosing a document database, we will need to invest in learning and understanding the specific technology we choose to use. Additionally, we will need to ensure that our application's data model fits well with the document database's data model to maximize performance and scalability.

However, we believe that the benefits of using a document database outweigh the costs, and that it is the best fit for our application's requirements and constraints.