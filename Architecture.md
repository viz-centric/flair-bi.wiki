# Introduction

**Flair BI** is a highly available, cloud native, distributed system which is built to address the nead of oraganizations looking to scale their business and operationnal intelligence workloads. With the increasing adoptability of cloud and need for real-time event driven insights, it has become very challenging to scale some of the last decades BI tools, as they tend to scale vertically and its cost of ownership grows exponentially.

With these as our major drivers, we started of with Flair-BI which has been build to solve the following problems:
- Scalable
- Event driven
- Reduced cost of ownership
- Interoperable
- Cloud native
- Secure

## High-Level Architecture

![Flair BI High-Level Architecture](./images/container-diagram.v1.png)

## Motivation and Rationale
A decade ago, it was totally fine to have a BI tool, which would read the data from datawarehouse sytems, load it into a BI applications memory and perform operations on that data and serve the results to its users. All of this was batch oriented and the BI application would have to reload data periodically to make sure it serves upto date information. This was all good until the data volumes have stopped fitting into the applications memory and the only way you could scale these applications is vertically or in some cases, duplicate the cache in multiple servers and facilitate more users to gain insights by loadbalancing the traffic. 

Flair-BI achieves scalability by adding more nodes to overloaded components which enables the application to scale horizontally without any downtime and also scales down when the utilization comes down using `docker` and `kubernetes` which makes it **cloud native**. All the queries are executed at the source by leveraging the power of rapidly growing performant data storage and procesing systems. This gives users to use their existing datasources with out having to duplicate any data in the application layer in Flair BI. 

In most of the traditional BI tools, there is an intermediatory data storage layer which needs to be created. With increasing volume of data and cloud adoptability, keeping intermediatory data in sync is a very chalenging task and offcourse the egress costs in a cloud environment (if the BI solution is hosted on prem) empties up your wallet.

As any architectural decision you make, there is a trade-off here. Reading data from memory is drastically faster than ready the data from its source and move it over the network every time. We address this issue by using an **intelligent caching layer** which caches only the data which the user is interested in. This way, the [Cache engine](https://github.com/viz-centric/flair-bi/wiki/Cache-engine) makes the most of the memory and delivers a blissful user experience

Also, one of the key feature which most of these BI vendors tend to lack is the ability to support event driven insights which is the need of the hour. Since most of these systems are batch oriented, these user needs have been left unattended. Flair BI is a distributed system which uses messaging at its core for all inter-service communications. This opens up the posibility for Flair BI to such **even driven** requirements and provide insights based on events happening in real time.

With all of these good things comes greater responsibility to keep the system secure. Flair BI address security in multiple layers
- Authentication
- Authorization
- Encryption over the wire
- Encryption at rest
- Application vurnability checks 

Please check out our [Security](https://github.com/viz-centric/flair-bi/wiki/Security) documentation to get a detailed insight into securing Flair BI applicationn
