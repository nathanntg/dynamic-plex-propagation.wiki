The algorithm works on [dynamic networks](https://github.com/nathanntg/dynamic-plex-propagation/wiki/Networks-and-dynamic-networks) and aims to identify connected communities and track them through time (that is, as the network dynamics change).

The best way to illustrate this idea is with an example network. The image below depicts a 25 vertex network, with twelve edges:

![Example network](https://github.com/nathanntg/dynamic-plex-propagation/blob/master/example/images/graph.png)

By visually inspecting the network, it appears that there seem to be two small communities, where vertices are generally interconnected. There are different terms that can be used to formalize this interconnectivity. For example, if a set of vertices is fully interconnected, it is called a **clique**. The three vertices at the top of the image form a clique, as there are three edges (i.e., it would not be possible to draw another edge between these vertices). Cliques are a relatively conservative description of a community. For example, the square in the bottom left is not a clique (although each triangle is).

In order to relax that constraint a bit, we use the idea of a `k-plex`. A k-plex is a set of `n` vertices where each vertex is connected to `n - k` other vertices in the set. This allows a broader definition of communities, where all vertices are almost fully interconnected. (For `k = 1`, k-plexes are the same as cliques.) But if we use `k = 2`, suddenly the square in the bottom can be identified as a community, as each of the four vertices (`n = 4`) is connected to at least 2 other vertices in the set (`n - k = 4 - 2 = 2`).

The algorithm initially looks through each time point and identifies all communities by finding all k-plexes. The network has parameters for `k`, determining how interconnected a k-plex must be, and `m`, the minimum size for a k-plex. By default, `k = 2`, so the algorithm searches for 2-plexes, and `m = 4`, so the algorithm searches for 2-plexes with 4 or more vertices.

After processing the above network, it would produce two communities as shown in the colored image below:

![Example network with community annotations](https://github.com/nathanntg/dynamic-plex-propagation/blob/master/example/images/graph-communities.png)