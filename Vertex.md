For testing and benchmarking purposes the Vertex encoding by [FlatlandASP](https://github.com/VictosVertex/flatland-asp) is added to the collection of encodings.

## General Concept

This encoding introduces the concept of a graph based view of the environment. All decision points, meaning cells where actions besides `forward` and `halt` are possible, are turned into vertices, while all other cells make up the edges between these. One special case are train stations, while these are usually on cells that don't count as decision points, they are still turned into vertices of the graph.

By only allowing the `halting` action on vertices and the first cell before entering a vertex, the impact of non-decision cells is greatly reduced.

A solution to the problem is then a path from the starting vertex to the target vertex using edges between vertices.

For a full detailed explanation visit the [FlatlandASP Wiki](https://github.com/VictosVertex/flatland-asp/wiki/Vertex-Encoding)