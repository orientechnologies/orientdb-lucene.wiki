### How to create a Full Text Index using Lucene Engine

Full text index can be created using the OrientDB SQL syntax as written [here](https://github.com/orientechnologies/orientdb/wiki/Indexes). Specify the index engine to use the lucene full text capabilities.
Syntax:
```
CREATE INDEX <name> ON <class-name> (prop-names) FULLTEXT ENGINE LUCENE
```

Example

```
create index City.name on City (name) FULLTEXT ENGINE LUCENE
```

Index can also be created on n-properties:

Example:
```
create index City.name_description on City (name,description) FULLTEXT ENGINE LUCENE
```

This will create a basic lucene index on  the properties specified. If the analyzer is not specified,
the default will be the [StandardAnalyzer](http://lucene.apache.org/core/4_7_0/analyzers-common/org/apache/lucene/analysis/standard/StandardAnalyzer.html).
To use a different analyzer use the field analyzer in the metadata JSON object in the CREATE INDEX syntax.

Example
```
create index City.name on City (name) FULLTEXT ENGINE LUCENE METADATA {"analyzer":"org.apache.lucene.analysis.en.EnglishAnalyzer"}
```

### How query a Full Text Index


