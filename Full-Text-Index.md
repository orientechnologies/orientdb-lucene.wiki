# Lucene Full Text Index

A full text index can be created using the OrientDB SQL syntax as written [here](https://github.com/orientechnologies/orientdb/wiki/Indexes). You must specify the index engine to use to enable the lucene full text capabilities.

Syntax:

```sql
CREATE INDEX <name> ON <class-name> (prop-names) FULLTEXT ENGINE LUCENE
```

Example

```sql
create index City.name on City (name) FULLTEXT ENGINE LUCENE
```

An index can also be created on n-properties:

Example:
```sql
create index City.name_description on City (name,description) FULLTEXT ENGINE LUCENE
```

This will create a basic Lucene index on the properties specified. If the analyzer is not specified,
the default will be the [StandardAnalyzer](http://lucene.apache.org/core/4_7_0/analyzers-common/org/apache/lucene/analysis/standard/StandardAnalyzer.html).
To use a different analyzer use the field analyzer in the metadata JSON object in the CREATE INDEX syntax.

Example:
```sql
create index City.name on City (name) FULLTEXT ENGINE LUCENE METADATA {"analyzer":"org.apache.lucene.analysis.en.EnglishAnalyzer"}
```

The Index can also be created with the Java API. Example:

```sql
OSchema schema = databaseDocumentTx.getMetadata().getSchema();
OClass oClass = schema.createClass("Foo");
oClass.createProperty("name", OType.STRING);
oClass.createIndex("City.name", "FULLTEXT", null, null, "LUCENE", new String[] { "name"});
```

### How to query a Full Text Index

The full text index can be queried using the custom operator `LUCENE` using the [Query Parser Syntax](http://lucene.apache.org/core/2_9_4/queryparsersyntax.html) of Lucene. Example:

```sql
select * from V where name LUCENE "test*"
```

will look for test, tests or tester etc..

#### Working with multiple field

To query multiple fields use this special syntax:

```sql
select * from Class where [prop1,prop2] LUCENE "query"
```

If the query is a plain string the engine will parse the query using [MultiFieldQueryParser](http://lucene.apache.org/core/4_7_0/queryparser/org/apache/lucene/queryparser/classic/MultiFieldQueryParser.html) on each indexed field.

To execute a more complex query on each field surround your query with `()` parentheses, to use specific fields.

Example:
```sql
select * from Class where [prop1,prop2] LUCENE "(prop1:foo AND props2:bar)"
```

With this syntax the engine parses the query using the [QueryParser](http://lucene.apache.org/core/4_7_0/queryparser/org/apache/lucene/queryparser/classic/QueryParser.html).

### Create a manual Lucene Index

Starting from 2.1, the plugin supports index creation without the need of a class

To create a manual index use this syntax

```
CREATE INDEX <name> FULLTEXT ENGINE LUCENE  [<key-type>] [METADATA {<metadata>}]
```

Example 

```
create index Manual FULLTEXT ENGINE LUCENE STRING,STRING
```

You can then insert values in the index as follows:

```
insert into index:manual (key,rid) values(['Enrico','Rome'],#5:0)
```

and query the index:

```
select from index:manual where key LUCENE 'Enrico'
```