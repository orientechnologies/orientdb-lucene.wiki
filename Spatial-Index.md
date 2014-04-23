For now the Index Engine can only index Points. Othere Shapes like rectangles and polygons will be added in the future.

### How to create a Spatial Index

The index can be created on a Class that has two fields declared as Double (latitude,longitude) that are the coordinates of the Point.

For example we have a Class `City` with 2 double fields `latitude` and `longitude`.
To create the spatial index on City use this syntax.

```
create index City.l_lon on City(latitude,longitude) SPATIAL ENGINE LUCENE
```

### How to query the Spatial Index