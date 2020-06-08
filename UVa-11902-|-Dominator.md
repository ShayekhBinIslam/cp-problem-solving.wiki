### [Problem Statement](https://onlinejudge.org/index.php?option=onlinejudge&Itemid=8&page=show_problem&problem=3053)
In graph theory, a node X dominates a node Y, if every path from the predefined start node to Y must go through X. If Y is not reachable from the start node then node Y does not have any dominator. By definition, every node reachable from the start node dominates itself. In this problem, we will be given a directed graph and we have to  find the dominators of every node where the 0-th node is the start node.
| | |
|-|-|
![dominator-image-example](https://github.com/ShayekhBinIslam/cp-problem-solving/blob/master/wiki/img/dominator.jpg) |  For the graph here, 3 dominates 4, since all the paths from 0 to 4 must pass through 3. 1 doesn't dominate 3 since there is a path 0-2-3 that doesn't include 1.



### Discussion
At first we have find the reachable nodes from the 0-th node, and store the result. Then, by taking each of the nodes , say u, we find reachable nodes after removing that node (u). Now, for u to dominate a node v (v can be the same node as u), u must be reachable from the 0-th node before the removal of u. And v must become unreachable after the removal of u from the graph.

### Pseudocode (DFS)
```
Run DFS from the 0-th node to get initial reachability
Run DFS again from the 0-th node after virtually removing
    the starting node to get final reachability
Compare two reachability-results
```