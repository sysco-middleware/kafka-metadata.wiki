# Data Model

## Topic Metadata

### Fields

- name: String* = Topic Name (Primary Key)
- logicalName: String = Logical Name of Topic
- operational: Operational = Topic Operational metadata
- organizational: Organizational = Topic Organizational metadata

## Operational Metadata

### Fields

- name: String = Topic Name
- numPartitions: Int = Number of Partitions
- replicationFactor: Short = Factor of Replication per Partition
- replicaAssignements: ReplicaAssignments //TODO complete replica assignment
- configs: Map[String, String] = Topic Configuration Names and Values.

## Organizational Metadata

- annotations: Map[String, List[String]] = Key Value pairs of organizational
    metadata fields and list of values.
