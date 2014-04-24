Welcome to the orientdb-lucene wiki!

orientdb-lucene is compatible with OrientDB >= 1.7 (also 1.7-SNAPSHOT)

### How to install orientdb-lucene

Go to the [releases](https://github.com/orientechnologies/orientdb-lucene/releases) page, pick up a release
and put the jar in your OrientDB installation  under the `lib` directory. Restart the server and start using Lucene.

OR

Clone this project and run
`mvn assembly:assembly` and copy the jar (orientdb-lucene-version-dist.jar) from target folder into the 'lib' directory of your OrientDB installation

### How to use orientdb-lucene


Orientdb-lucene for now supports to types of index

1. [Full Text index](Full-Text-Index)
2. [Spatial Index](Spatial-Index)

