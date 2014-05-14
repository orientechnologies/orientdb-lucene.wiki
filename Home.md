Welcome to the orientdb-lucene wiki!

orientdb-lucene is compatible with OrientDB >= 1.7 (also 1.7-SNAPSHOT latest)

### How to install orientdb-lucene

Go to the [releases](https://github.com/orientechnologies/orientdb-lucene/releases) page, pick up a release
and put the jar in your OrientDB installation  under the `plugins` directory. Restart the server and start using Lucene.
If the plugin is correctly installed, you will se a in the server log:
`INFO Lucene index plugin installed and active. Lucene version: LUCENE_47 [OLuceneIndexPlugin]`


OR

Clone this project and run
`mvn assembly:assembly` and copy the jar (orientdb-lucene-version-dist.jar) from target folder into the 'lib' directory of your OrientDB installation

### How to use orientdb-lucene


Orientdb-lucene for now supports to types of index

1. [Full Text index](Full-Text-Index)
2. [Spatial Index](Spatial-Index)

