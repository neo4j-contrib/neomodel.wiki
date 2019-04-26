# Introduction
This section of the Wiki is a review and summarisation of 'neomodel's [list of issues](https://github.com/neo4j-contrib/neomodel/issues), as of March 2019.

At its `3.3.1` release, `neomodel` already contains a number of very useful OGM characteristics for Neo4J's backend. These have been added by approximately 28 contributors (via a Changelog enumeration) who have either added features out of their own use-cases or by responding to issues raised by `neomodel` users.

Some of these "issues" however represent ideas that would take longer to incorporate to `neomodel`, primarily because they imply some form of redesign.

In view of an upcoming major release, this document aims to collect together a number of features contributors might want to consider working on.

**Please note:** The list has not been finalised yet. *Work in progress*

## Improvements

### Infrastructure / Framework
Refers to improvements in the Python distribution files, test scripts, Travis CI scripts and anything that revolves around "serving" `neomodel`.

* Neo4J Python driver.
    * [Don't pin the version of the neo4j driver](https://github.com/neo4j-contrib/neomodel/issues/290)
        * ACTION: **Pin the driver but update code so that it works with the latest version**.


### Documentation
The documentation would benefit from a thorough proof reading in general to ensure that examples are consistent and match the functionaltiy of the current release. 

More specific issues are as follows:

* [Properties beginning with underscore can be ignored by `neomodel`](https://github.com/neo4j-contrib/neomodel/issues/279)
* [Email property seems to be required](https://github.com/neo4j-contrib/neomodel/issues/369)
* [Bad type in string docs of `get_or_create`](https://github.com/neo4j-contrib/neomodel/issues/371) (Same thing also true for `create`)
* [Docs on exception raised by Structurednode.nodes.get is incorrect](https://github.com/neo4j-contrib/neomodel/issues/301)
 

## Features

### General
1. [Improve `neomodel`'s `in` operator to work over any iterable](https://github.com/neo4j-contrib/neomodel/issues/443)
1. [Implement Composite keys](https://github.com/neo4j-contrib/neomodel/issues/286)
2. [Implement a "migration tool" that can infer and apply modifications to a neo4j dbms so that it reflects the models](https://github.com/neo4j-contrib/neomodel/issues/422#issuecomment-470896817)
3. [Implement `in` operator for fields of type `Array`](https://github.com/neo4j-contrib/neomodel/issues/284)
4. [Implement `Path` data type resolution](https://github.com/neo4j-contrib/neomodel/issues/130)
5. [Implement *"...some kind of prefetch mechanism, like in Django..."*](https://github.com/neo4j-contrib/neomodel/issues/250)

### `Relationship` management
1. [Revamp `Relationship` semantics](https://github.com/neo4j-contrib/neomodel/issues/282)
    * Have the label of the relationship declared along with the relationship class to prevent assigning a model to the wrong relationship label. This would also help with inheritance as it would be impossible to assign the wrong relationship label to a derived class.
2. [Enforce `Relationship` multiplicity](https://github.com/neo4j-contrib/neomodel/issues/352) (also, [here](https://github.com/neo4j-contrib/neomodel/issues/275)).
3. [Introduce `prevent_loops` constraint for reflexive relationships](https://github.com/neo4j-contrib/neomodel/issues/252)
    * This could lead to the definition of a `ReflexiveRelationship`. Explicitly setting the relationship type to
      "Reflexive" would imply that the node gets a `To` (or `From`) relationship added towards nodes of the 
       same type as the one attempted to be created, with its own relationship label **and** optional parameter
      `prevent_loops`.
4. [Introduce ordering by a relationship property attribute in `neomodel` queries](https://github.com/neo4j-contrib/neomodel/issues/257)
    * Also related to [this](https://github.com/neo4j-contrib/neomodel/issues/277)

### Properties

####  `StringProperty`
1. [Make `choices` parameter a callable](https://github.com/neo4j-contrib/neomodel/issues/291)
2. [Enforce a Max Length Check](https://github.com/neo4j-contrib/neomodel/issues/338)
   *. [Warn against using very long string attributes as indices](https://github.com/neo4j-contrib/neomodel/issues/377)

#### `DiskFileProperty`
1. [Implement a `Property` for handling files (stored externally) as properties](https://github.com/neo4j-contrib/neomodel/issues/240)

#### `DecimalProperty`
1. [Implement a `Property` for handling monetary values](https://github.com/neo4j-contrib/neomodel/issues/235)

#### `Date*` Properties

1. [Update the data marshaling to convert from and to native data types](https://github.com/neo4j-contrib/neomodel/issues/441)

### Query management

1. Consistency of returned results from `neomodel`'s query mechanism
    * [Implement consistent use of `NodeSet` to enrich querying capabilities](https://github.com/neo4j-contrib/neomodel/issues/232)
        * [Possibly also related to returning Django `QuerySet` from neomodel](https://github.com/neo4j-contrib/neomodel/issues/394)
        * [Possibly also related to `match()` returning `Traversal` rather than `NodeSet`](https://github.com/neo4j-contrib/neomodel/issues/277)
2. [Implement filtering on generic cypher expression](https://github.com/neo4j-contrib/neomodel/issues/343)
3. [Review and expand the use of backtics](https://github.com/neo4j-contrib/neomodel/issues/292#issuecomment-478381454)

### Implement / Revamp batch operations (potentially asynchronous)
* Any interaction with the database layer via neomodel is known to be slow. This is because every interaction 
  is translated into a query and every query runs into its own session. The alternative to this currently is to 
  start a transaction which will effectively gather a number of queries (within the transaction) and apply them 
  in one big block to the database directly.
 * Another way that this is dealt with is by writing CYPHER queries that accept a large number of "parameters" 
   in the form of an array that is "unwinded" before applying the operation to the database. This is currently 
   used within `neomodel` in what has been called [Batch Operations](https://neomodel.readthedocs.io/en/latest/batch.html).
* This however is limited to the CREATE and UPDATE operations and a number of different issues have been created
  so far that point towards more general aspects of "batch operations" that could be added to neomodel. These are
  as follows:
    1. [Make `clear_neo4j_database` iterative](https://github.com/neo4j-contrib/neomodel/issues/407)
    2. [Generators for large datasets](https://github.com/neo4j-contrib/neomodel/issues/135)
    3. [Consider lazy instantiation of queries for `DELETE, UPDATE` operations](https://github.com/neo4j-contrib/neomodel/issues/353)

### Transaction management
1. [Guard against cluster structure changes](https://github.com/neo4j-contrib/neomodel/issues/335) (also, [here](https://github.com/neo4j-contrib/neomodel/pull/398))
2. [Improve client-server sync for specific operations](https://github.com/neo4j-contrib/neomodel/issues/303)
3. [Implement nested transactions](https://github.com/neo4j-contrib/neomodel/issues/295)
4. [Close sessions explicitly](https://github.com/neo4j-contrib/neomodel/issues/259)
5. [Implement Neo4j bookmarks for causal clustering synchronisation](https://github.com/neo4j-contrib/neomodel/issues/257).
