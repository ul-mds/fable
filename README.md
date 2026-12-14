# FABLE: Federated Anonymized Bloom filter Linkage Engine

The <u>F</u>ederated <u>A</u>nonymized <u>B</u>loom filter <u>L</u>inkage <u>E</u>ngine (FABLE) is a lightweight,
standalone framework for multi-party privacy-preserving record linkage (PPRL) based on Bloom filters, with a trusted
third-party protocol. It enables institutions to identify records that refer to the same person without exchanging
sensitive identifying data. FABLE integrates person-level data from a Master Patient Index (MPI) to preprocess and mask
data into Bloom filters, which are then shared with a trusted linkage unit. FABLE separates the preprocessing and
masking steps at the data owner's site from the matching step at a trusted third-party. This makes it suitable for both
single- and multi-institution scenarios, and it can be readily deployed using Docker.

## Features

- **Microservice architecture**: Services with REST interfaces and simple Docker deployments.
- **Federated linkage**: A trusted third-party unit manages matching sessions, while data owners keep raw personal data
  on site and share only masked Bloom filters.
- **Pluggable data source adapters**: A well-defined adapter interface to connect any MPI and pseudonymization service,
  with a proof-of-concept integration for [E-PIX](https://www.ths-greifswald.de/en/researchers-general-public/e-pix/)
  and [gPAS](https://www.ths-greifswald.de/en/researchers-general-public/gpas/).
- **Configurable preprocessing**: Attribute-level normalization, date transformation, and phonetic algorithms such as
  Soundex, Metaphone, and Cologne Phonetics.
- **Flexible masking**: CLK, RBF, or CLKRBF filters with multiple hashing strategies and HMAC-based keyed hashing.
- **Built-in hardening**: Salting, balancing, XOR-folding, randomized response, rule 90, and rehashing.
- **Synthetic weight estimation**: Entropy-based attribute weighting from
  [Faker](https://github.com/joke2k/faker)-generated data, so no real person data is needed to tune the Bloom filter.
- **Scalable matching**: Various similarity metrics with flexible aggregation, and parallel task processing.

## Architecture

This section provides a high-level overview of FABLE's architecture. The protocol assumes the involvement of three types
of actors: data analysts, authorities or data owners, and a trusted linkage unit. Data analysts interact with the
trusted linkage unit to create matching sessions. They can then resolve given pseudonyms at a data owner's site to the
corresponding personal data via the connected MPI. This data is then preprocessed, masked, and sent to a specified
matching session at the Broker where the matching is executed automatically. Finally, an authority's matching results
can be retrieved via its Resolver.

<p align="center">
  <img src="assets/fable-architecture.svg" width="500" alt="Architecture of FABLE">
</p>

For more detailed information about the specific components, please read the next section.

## Software components

The available software components can be divided into two categories: services and packages. Each component is labeled
with a badge that indicates the most recent release version of that component. Find below a list of all the components,
together with a brief description. For more technical details and examples on how to use them, please follow the
provided links.

- **Services**: All services are HTTP-based and are implemented using the [FastAPI](https://fastapi.tiangolo.com/)
  framework running on a [Uvicorn](https://uvicorn.dev/) ASGI web server. Uvicorn supports multiple worker processes and
  distributes incoming requests between them. The number of workers can easily be set for the FABLE services in the
  entrypoint command for the Docker container. See the provided Docker Compose files in the different repositories for
  examples.
  - [**PPRL service**](https://github.com/ul-mds/fable-pprl-service) <img src="https://img.shields.io/github/v/release/ul-mds/fable-pprl-service?cacheSeconds=0&label" style="vertical-align: middle;">:
    This service provides all the functionalities required for a full PPRL pipeline. It divides the pipeline into three
    main steps: preprocessing the records, masking into Bloom filters, and matching the masked records. Therefore, it
    provides one endpoint for each step. The service must be assigned a role according to where it is operated, based on
    the architecture. One role allows the service to expose only the preprocessing and masking endpoints, while the
    other role allows the service to expose only the matching endpoint. For local testing purposes, all endpoints can be
    exposed.
  - [**Broker service**](https://github.com/ul-mds/fable-broker) <img src="https://img.shields.io/github/v/release/ul-mds/fable-broker?cacheSeconds=0&label" style="vertical-align: middle;">:
    The Broker facilitates multi-party PPRL within a trusted third-party environment. It manages match sessions, accepts
    bit vectors from various clients, assigns matching tasks to workers in the background, and delivers results to
    clients once the matching process is complete. It is split into two separate services. One is the web API and the
    other is distributed task queue, which is powered by [Celery](https://docs.celeryq.dev/en/stable/getting-started/introduction.html).
    The web API provides the interface, while the task queue handles intensive tasks such as persisting and matching
    records. The results of matching tasks are stored in a [Neo4j](https://neo4j.com/) graph database.
  - [**Resolver service**](https://github.com/ul-mds/fable-resolver) <img src="https://img.shields.io/github/v/release/ul-mds/fable-resolver?cacheSeconds=0&label" style="vertical-align: middle;">:
    The Resolver is responsible for resolving given pseudonyms to their related personal data by leveraging an MPI
    service. The core idea is to ensure compatibility with various MPI services by defining an interface that an
    MPI-specific adapter needs to implement in order to be compatible with the Resolver. Therefore, it must be
    operational at each site wishing to participate in the PPRL protocol. It encodes personal data into Bloom filters
    and sends these to the Broker for matching. Finally, it retrieves any matches found for the filters submitted by
    this site from the Broker.
- **Packages**: Furthermore, there are Python packages that are utilized by the services, but which can also be used by
  analysts. The packages are distributed via [PyPI](https://pypi.org/), which means that they can be installed easily
  and in the same way as any other Python package via `pip`.
  - [**Client**](https://github.com/ul-mds/fable-client) <img src="https://img.shields.io/github/v/release/ul-mds/fable-client?cacheSeconds=0&label" style="vertical-align: middle;">:
    The Client package contains HTTP-based clients based on [httpx2](https://pypi.org/project/httpx2/) for communicating
    with the servers provided by the PPRL service, the Broker, and the Resolver. It also contains a command-line
    application that utilizes the library to process CSV files. The HTTP clients for the Broker and the Resolver, in
    particular, expose the main communication interfaces for data analysts.
  - [**Core**](https://github.com/ul-mds/fable-core) <img src="https://img.shields.io/github/v/release/ul-mds/fable-core?cacheSeconds=0&label" style="vertical-align: middle;">:
    FABLE's Core package provides several functionalities to perform PPRL based on Bloom filters. It is primarily
    supported by the [bitarray](https://pypi.org/project/bitarray/) package, which implements memory-efficient arrays of
    booleans in Python.
  - [**Model**](https://github.com/ul-mds/fable-model) <img src="https://img.shields.io/github/v/release/ul-mds/fable-model?cacheSeconds=0&label" style="vertical-align: middle;">:
    This is a collection of model classes that are used by FABLE's services for validation, serialization, and
    deserialization. This is achieved through the use of [Pydantic](https://pydantic.dev/docs/validation/latest/get-started/).

## License

Each of the software components is distributed under the MIT license.
