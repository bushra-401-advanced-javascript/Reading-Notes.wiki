# Graphs

- **Graphs are a type of DS that is a non-linear, collection of nodes (called _vertices_) that are connected by line segments (called _edges_)**

### Some Graphs Terminology:

Term | Definition
-----|-----------
Vertex | (or a node) is a data object that can have zero or more adjacent vertices.
Edge | a connection between two nodes.
Neighbor | the adjacent nodes of a node.
Degree | the number of edges connected to that vertex.


## Types of Graphs

### Undirected Graphs according to directions

- each edge is undirected or bi-directional
- does not move in any direction
- `edges = # vertices + 1`

#### Directed Graphs (Digraph)

- every edge is directed
- has direction; each node is directed at another node with a reference to the next node


## Types of Graphs according to connections

### Complete Graphs

- all nodes are connected to all other nodes

### Connected Graphs

- all of vertices/nodes have at least one edge

### Disconnected Graphs

- some vertices may not have edges

## Types of Graphs according to cyclization

### Acyclic Graph

- a directed graph without cycles
- a cycle is when a node can be traversed through and potentially end up back at itself
### Cyclic Graphs

- a graph that has cycles
- a cycle is defined as a path of a positive length that starts and ends at the same vertex

## Graph Representation

### Adjacency Matrix

### Adjacency List