![Flair BI Security](./images/security.png)

- [Introduction](#introduction)
- [Responsibility matrix](#responsibility-matrix)
- [Layers](#layers)
  - [Authentication](#authentication)
    - [Application based authentication](#application-based-authentication)
    - [Using LDAP](#using-ldap)
    - [Okta](#okta)
  - [Authorization](#authorization)
  - [Data in transit](#data-in-transit)
  - [Data at rest](#data-at-rest)
    - [Credentials](#credentials)
  - [Network](#network)
  - [Hardware](#hardware)
  - [Operating system](#operating-system)
  - [Flair docker images and binaries](#flair-docker-images-and-binaries)

# Introduction 
Securing a deployed instance of the **Flair BI** is a **Shared Responsibility model**. This states that the security is shared between the `Flair` application and the `Organization` hosting the application. This document goes though all the layers of security any organization would like to implement and the responsibilities of these layers.

# Responsibility matrix

Matrix below represents a summary of the shared responsibility model.

| Layer                            | Self hosted | SaaS (Comming Soon) |
|----------------------------------|-------------|---------------------|
| Authentication                   | Flair       | Flair               |
| Authorization                    | Flair       | Flair               |
| Data in transit                  | Flair       | Flair               |
| Flair docker images and binaries | Flair       | Flair               |
| Data at Rest                     | Self        | Flair               |
| Network                          | Self        | Flair               |
| Hardware                         | Self        | Flair               |
| Operating system                 | Self        | Flair               |

# Layers

## Authentication
Authentication in **Flair BI** as of today can be setup in three ways.

### Application based authentication 
Users can be authenticated against application database.
Here application handle identity management and authenticate a user against `Flair's identity`. However, this is not recommonded for production usage.

### Using LDAP
`Flair BI` can be connected to enterprise LDAP for authenticaion. User will be replicated to application databased with metadata.

### Okta

`Flair BI` interagtes with identity provider [OKTA](https://www.okta.com/) using OAuth. When a user tries to login to Flair BI, they would be authenticated against the identity provider.

You can find more information in the [Authentication](https://github.com/viz-centric/flair-bi/wiki/Authentication) process.

To understand more about how to configure OKTA check this [page](https://github.com/viz-centric/flair-bi/wiki/OKTA-Configuration)

## Authorization

Authorization to the data is taken care of by the `Flair BI` application. As a Flair administrator you can configure a users access levels from the admin panel. This will restrict or grant access to the users based on the users privilages.

## Data in transit

All inter-service communication in `Flair BI` support mutual TLS and the data transfer over the wire is encrypted. All of this can be configured and is recommonded. If you need Flair to access datasources over the internet, then its wise to configure SSL for these sources too. So that the communication between `Flair Engine` and the `dataource` is encrypted over the wire.

## Data at rest
All data at rest can be encrypted and its the **responsibility of the oraganization** to make sure that postgres storage is encrypted at rest.

### Credentials
All credentials are encrypted before writing to the database and hence can only be decrypted by the application. We use [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard) for application encryption

## Network
Network layer security has to be taken care of by the organization running the application under the shared resposibility model.

## Hardware
Flair BI does not deal with any hardware security and it is the responsibility of the organization running the application to maintain, monitor and patch the hardware as needed under the shared resposibility model

## Operating system
Operating system security needs to be taken care of by the organization running the application under the shared resposibility model. We recommand running the application on Linux and make sure you use a configuration management tool like [Puppet](https://puppet.com/) or [Chef](https://www.chef.io/) to add patches as need be. If you are in a cloud environment then AMI's and corresponding systems manager tools are recommended.

## Flair docker images and binaries
We recomand running Flair using our published [docker images](https://hub.docker.com/u/flairbi). All of these images are scanned and maintainerd by us. We make sure that all the binaries and docker images we produce do not contain any vulnerabilities.
