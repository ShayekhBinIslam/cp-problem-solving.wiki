### [Problem Statement](https://onlinejudge.org/index.php?option=onlinejudge&Itemid=8&page=show_problem&problem=3053)
In graph theory, a node X dominates a node Y, if every path from the predefined start node to Y must go through X. If Y is not reachable from the start node then node Y does not have any dominator. By definition, every node reachable from the start node dominates itself. In this problem, we will be given a directed graph and we have to  find the dominators of every node where the 0-th node is the start node.

![dominator](https://app.diagrams.net/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=dominator#R3VjbcpswEP0aHtNBCEj8GF%2BadKbttONOk%2FSlowEZlGJEhbBxv76SETcZUjv1pfTJ2qPVerXnLBIYcLLM7xhKwg%2FUx5FhmX5uwKlhWQAAV%2FxIZFMi5nWBBIz4BWbWwJz8wsqxRDPi41RhBcQpjThJ2qBH4xh7vIUhxui67bagkd8CEhTgVhoSmHsowjtuD8TnYYHeOA3ve0yCkFf7UzNLVDorIA2RT9cNCM4MOGGU8mK0zCc4ktVr1%2BVtz2yVGMMx32fBR3j3hD5%2F%2Ff4jeMbml2%2F5PXr3cKWirFCUqQ0blhuJeOMFFWFF1nyjSuH%2BzGg5cZVuiboVDtBN8npSjAL5a5ZhRD5FpAJXpaiCWiJHQaUwxuuQcDxPkCdn1kJOAgv5MhIWEEOUJgW%2FC5Jjvwq1wozjvLckoCq0kCimS8zZRrioBbDkRqnzRpnrBtMKChsklxhS2gqqwHX5xUAxcAAb1onYAINgwzLbbFT2peiAJ6LDGgQdtv2P0WGfiA44CDr0Z1VlX4oOYO0WyBdnpzIp4yENaIyiWY2OGc1iX5Zkagqr9nlPaaKK94w536iLAMo4bZcW54Q%2FyuVvHGU9qWByPM2bxkYZRZ4yuZdrL%2FZCM%2BbhFzbtdHPEcIQ4WbXjd1VcLf1EyVaxJbdum1tbJ40jFmCuVmm8VWm8nkrnRJ1lD7Kz7EtfA9wOOvSCxf6tvN0Ky4tQmhJPa5NYJNLoE2lWjSKNulO21uGtUkjyT5eZ3aI3iup0FLXE%2FrajNE6BpZFVdPpOR%2B0GAlog%2B7ytef1faAFeUgu2eSwtWD03ojNpYXRMLbSUUAujRwvdxy4417Fr7akz%2B5I6A6OeG9qhOgPaM8c%2Bs87Kvz%2BK0MCghAaHIDRHezODziuFZuv3TnhmoXV9fhre6dbzUnCmm47Oof6w2Pt00wONjiUGYdafOQv3%2BmsxnP0G)

### Discussion
At first we have find the reachable nodes from the 0-th node, and store the result. Then, by taking each of the nodes , say u, we find reachable nodes after removing that node (u). Now, for u to dominate a node v (v can be the same node as u), u must be reachable from the 0-th node before its removal. And v must remain unvisited after its removal from the graph.

### Pseudocode (DFS)
```
Run DFS from the 0-th node to get initial reachability
Run DFS again  from the 0-th node after virtually removing starting node to get final reability.
Compare two reachability-results.

```