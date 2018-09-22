# Datastore comparison
 
| Feature (and the prefered option)                     | mongo | cassandra |
| :---------------------------------------------------- | :---: | :-------: |
| [Persistance schema model](#persistance-schema-model) | [x]   | [ ]       |
| [Indexes](#indexes)                                   | [x]   | [ ]       |
| [HA](#high-availability)                              | [ ]   | [x]       |
| [Scalability](#scalability)                           | [ ]   | [x]       |
| [Custom query language](#query-language-support)      | [ ]   | [x]       |
| [Performance](#Performance)                           |
| [Aggregation](#aggregation)                           |


## Persistance schema model

 ### Mongo DB
  * Offers domain-like object model persistance in DB
  * Offers easy access to hierarchies of fields and properties

 ### Cassandra
  * Tabular structure (rows & columns)
  * Each column must specify data type during creation

 > If your problem domain needs a rich data model then MongoDB is a better fit for you.

## Indexes
 ### Mongo DB
  * Easy to define indexes on any property of objects
  * Easy to query in-depth fields based on secondary indexes

 ### Cassandra
  * Cursor support for secondary indexes.
  * Single column secondary index based on equality

 > If your application needs secondary indexes and needs flexibility in the query model then MongoDB is a better fit for you.

## High Availability
 ### Mongo DB
  * Uses single-master / multi-slave model
  * If master goes down, takes 10-40 seconds to choose new master

 ### Cassandra
  * Uses multi-master model
  *  100% availability

 > If you need 100% uptime Cassandra is a better fit for you.

## Scalability
 Due to the single-master model of Mongo, writing in Mongo is much slower that Cassandra.

## Custom query language
 Cassandra has it's own query language named `CQL`; a subset of SQL without the support of `JOIN`, `OR`, etc.

## Performance
> stuff about performance

## Aggregation
 ### Mongo DB
  * Has its own aggregation framework

 ### Cassandra
  * Should use external tools like **Hadoop**, **Spark**, etc.