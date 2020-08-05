# Tree definitions and properties

A tree is an abstract data type that stores elements hierarchically. Formally, we define a _**tree**_ _T_ as a set of **_nodes_** storing elements such that the nodes have a _**parent-child**_ relationship that satisfies the following properties:

* If T is nonempty, it has a special node, called the root of T, that has no parent.
* Each node _v_ of _T_ different from the root has a unique _**parent**_ node _w_; every node with parent _w_ is a _**child**_ of _w_.