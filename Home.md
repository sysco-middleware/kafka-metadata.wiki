# Topic Metadata Service for Kafka Clusters

Topic Metadata Service is designed to enable collaboration and
governance for Kafka Topics.

## Goals

- Support grouping topics in Categories (e.g. "Public", "Weather", "Social", "Internal").
- Support annotating topics with Tags (e.g. "owner team", "producer", "consumer", "format", "version")
- Allow fast search of Topics by Categories and Tags.

## Architecture

Topic Metadata service is based on a client/server architecture.

### Topic Metadata Server Side

#### Promises

* Topic Metadata Service promises to return an updated list of existing Topics when requested.
* Topic Metadata Service promises to not keep a local representation of all topics, as this view can change
and is out of the scope of this service to maintain consistency with it.
* Topic Metadata Service promises to annotate *manage* topic with tags and categories.
* Topic Metadata Service promises to store *organizational metadata*, relying on Kafka Topics as a repository, 
base on its promise to persist this data without restriction of time by use of compaction.
* Topic Metadata Service promises to maintain a view of *managed* topics that represent the topics that 
has been selected to be managed.
* Topic Metadata Service promises to allow modification of *organizational metadata*.
* Topic Metadata Service promises to allow search of topics by *organizational metadata* (e.g. name, tags and categories).

## TODO

- [ ] Define Data Model for Topic Metadata.
- [ ] Evaluate different indexing approaches (e.g. full-text, graph, k/v) for storage.
- [ ] Evaluate method for exposing a query interface (e.g. GraphQL, REST, gRPC, mix)

### Potential Issues

- [ ] Support migration of metadata between topics when topics are recreated,
    removed and renamed, etc.
- [ ] Coupe with Kafka Security Model.
