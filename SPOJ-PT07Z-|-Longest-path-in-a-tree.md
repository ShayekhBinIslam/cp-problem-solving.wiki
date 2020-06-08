### Problem Statement
We are given an unweighted, undirected tree. We have to find the length of the longest path (from one node to another) in that tree. The length of a path in this case is number of edges we traverse from source to destination.

### Discussion
In the longest path, the ends must be two leaves. So, one of the end is the furthest node from any arbitrary node. Again, if we can identify one end, the other end must be the furthest node from the previously found end of the longest path. Here the longest path is not necessarily unique, and we can use distance finding algorithms to find two ends.

### Pseudocode (BFS)
```
Run BFS from any node
Find the furthest point from that node to find one end of the longest path
Run BFS again from the end found in the previous step to find the other end
```

