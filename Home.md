This project is based on a feedback loop for the creation of a road network.

1. The roads are generated tentatively by calls to a Directions Server.

2. Each time a road is added:

    2.1. Its points, if new, are added to a set of indexed points with an auto-increment index;

    2.2. Its segments are added to a set of segments, represented by a pair of indices;

    2.3. The index pair is ordered, so that segments are bidirectional in nature, and stored only once disregarding the direction in which they are traversed.

3. Some check should be done then, to create the road network proper. That network should be a higher-order graph, where edges are mapped to entire road segments, which are connected among them by "nodes", which are points participating in more than two segments.

The data structures are the following:

- __Point__: a geographic position defined by latitude and longitude.
- __Road__: a sequence of `Point`.
