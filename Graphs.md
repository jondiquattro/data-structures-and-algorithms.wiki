There are two components to a graph, the vertices (node) and the edge (what connects the vertices).
There are a lot of types of graph directed - When any of the vertices are directed.
A connected graph is when every vertices has an edge (all vertices are connected to at least one edge)
A disconnected graph is when one or more vertices do not have an edge.
acyclic is a graph without cycles, a cycle is when a start vertices can potentially trace back to itself
Cyclic is when a graph has a cycle

An Adjacency matrix is a 2d array or matrix representing a graph.
an adjacency list is when you list the vertices and the draw an arrow from each item in the list to it's connections

A->b->C
B->a->d
C->a
D->b

A breadth first traversal visits all the vertices closest to the root and adds them to a queue, and then it dequeus and adds each dequeue's child to the queue which results in all vertices two places from the root and it repeats until all children have been visited

A depth first search uses a stack and marks each node visited with a flag, and as long as a node has children it gets added to the stack, once it finds a node that doesn't have children that haven't been visited it pops of the stack until it finds a node with children that haven't been visited and repeats the process until every connected node is visited.