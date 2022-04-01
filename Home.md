# Semantic Engine
## Objectives
We developed and implemented dedicated software components for Semantic Engine System as SEED, that is in charge to manage the semantic metadata, descriptions, queries, discoveries, retrieve, create and map descriptions and manipulate registries, federated queries and components interactions and interfaces. To make easier the interface and use of functionalities we present the external operations via APIs that are more agnostic and easy to use also for non-semantic experts.

![semantic engine](http://open-source.i3-market.eu/wp-content/uploads/2021/10/semantic1.jpg)

Figure 1 – High Level Backplane Blocks Diagram

## Building Blocks
![building blocks](http://open-source.i3-market.eu/wp-content/uploads/2021/10/semantic2.jpg)

Figure 2 – High level Operations of the Semantic engine system

For the Semantic subsystems in charge of dealing with “Semantic Data Management” we can highlight parts like:
* **Semantic Data Storage**: This component on receiving semantically annotated data push data into triple-store, for example, virtuoso. A Triple-store is database and responsible to store semantic data and process the SPARQL queries.

* **Semantic Data Storage**: This component on receiving semantically annotated data push data into triple-store, for example, virtuoso. A Triple-store is database and responsible to store semantic data and process the SPARQL queries.

* **Semantic Mapping**: This component does semantic mappings and transform data (JSON to RDF) received from API endpoints.

* **Vocabulary Management**: This environment keeps and manages all of the vocabularies, defined as i3-Market Semantic model, used in different operations of the semantic engine.
* **Offering Registration**: This component is basically REST APIs exposed as endpoints. Semantic engine exposes different endpoints for offering registration. Examples are:
    * register data provider,
    * register data offering of a data provider,
    * update data offerings,
    * deleting a data offering
    * query existing offerings, etc.
* **Offering Discovery**: This component is basically REST APIs exposed as endpoints. Semantic engine exposes different endpoints for offering discoveries and retrieve. Examples are:
    * Retrieve list of Data Offerings,
    * discover data offerings by Providers,
    * discover data offerings by parameters,
    * search for particular metadata, etc.
