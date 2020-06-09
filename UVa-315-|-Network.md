### [Problem Statement](https://onlinejudge.org/index.php?option=onlinejudge&page=show_problem&problem=251)
A Telephone Line Company is establishing a new telephone cable network. They are connecting several places numbered by integers from 1 to N. No two places have the same number. The lines are bidirectional and always connect together two places and in each place the lines end in a telephone exchange. There is one telephone exchange in each place. From each place it is possible to reach through lines every other place, however it need not be a direct connection, it can go through several exchanges. From time to time the power supply fails at a place and then the exchange does not operate. The officials from the company realized that in such a case it can happen that besides the fact that the place with the failure is unreachable, this can also cause that some other places cannot connect to each other. In such a case we will say the place (where the failure occurred) is critical. Now the officials are trying to find the number of all such critical places.


### Discussion
Here, one node becomes critical for connectivity, so this is an articulation problem. This can be solved using a modified version of DFS. We can store the ancestor-descendant relationship of the DFS spanning tree by the order of visit. We also have to store the lowest point of visit from the DFS spanning subtree of each vertex. Then, we can find the critical nodes by comparing the back-edges information from the pair of information stored for each vertex. Root will be considered as a special case.


### Pseudocode (Tarjan)
```
Run DFS as usual
Calculate the lowest point of visit considering tree edges and back edges
Check the conditions for articulation points
Take care of root separately
```