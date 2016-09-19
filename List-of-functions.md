<h3>Graph representation</h3>

[adj2adjL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adj2adjL.m): convert an adjacency matrix to an adjacency list;<br>
[adjL2adj](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adjL2adj.m): convert an adjacency list to an adjacency matrix;<br>
[adj2edgeL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adj2edgeL.m): convert an adjacency matrix to an edge list;<br>
[edgeL2adj](https://github.com/aeolianine/octave-networks-toolbox/blob/master/edgeL2adj.m): convert edge list to adjacency matrix;<br>
[adj2inc](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adj2inc.m): convert an adjacency matrix to an incidence matrix;<br>
[inc2adj](https://github.com/aeolianine/octave-networks-toolbox/blob/master/inc2adj.m): convert an incidence matrix to an adjacency matrix;<br>
[adj2str](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adj2str.m): convert an adjacency matrix to a string (text) graph representation;<br>
[str2adj](https://github.com/aeolianine/octave-networks-toolbox/blob/master/str2adj.m): convert a string (text) graph representation to an adjacency matrix;<br>
[adjL2edgeL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adjL2edgeL.m): convert an adjacency list to an edge list;<br>
[edgeL2adjL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/edgeL2adjL.m): convert an edge list to an adjacency list;<br>
[inc2edgeL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/inc2edgeL.m): convert an incidence matrix to an edge list;<br>
[adj2simple](https://github.com/aeolianine/octave-networks-toolbox/blob/master/adj2simple.m): remove self-loops, multi-edges, edge weights and symmetrize to produce a simple graph from a general adjacency matrix;<br>
[edgeL2simple](https://github.com/aeolianine/octave-networks-toolbox/blob/master/edgeL2simple.m): remove self-loops, multi-edges, edge weights and symmetrize to produce a simple graph from a general edge list;<br>
[symmetrize](https://github.com/aeolianine/octave-networks-toolbox/blob/master/symmetrize.m): symmetrize a square matrix;<br>
[symmetrizeEdgeL](https://github.com/aeolianine/octave-networks-toolbox/blob/master/symmetrizeEdgeL.m): symmetrize an edge list;<br>
[addEdgeWeights](https://github.com/aeolianine/octave-networks-toolbox/blob/master/addEdgeWeights.m): adding the weights of edges that occur multiple times in an edge list; summing weights;<br>

<h3>Basic routines</h3>

[getNodes](https://github.com/aeolianine/octave-networks-toolbox/blob/master/getNodes.m): return the list of nodes for varying graph representations;<br>
[getEdges](https://github.com/aeolianine/octave-networks-toolbox/blob/master/getEdges.m): return the list of edges for varying graph representations;<br>
[numNodes](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numNodes.m): number of nodes in the network;<br>
[numEdges](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numEdges.m): number of links in the network;<br>
[linkDensity](https://github.com/aeolianine/octave-networks-toolbox/blob/master/linkDensity.m): the density of links, i.e. the number of links divided by the number of node pairs;<br>
[selfLoops](https://github.com/aeolianine/octave-networks-toolbox/blob/master/selfLoops.m): number of edges that start and end at the same node;<br>
[multiEdges](https://github.com/aeolianine/octave-networks-toolbox/blob/master/multiEdges.m): number of edges that share origin and destination nodes with another edge; <br>
[averageDegree](https://github.com/aeolianine/octave-networks-toolbox/blob/master/averageDegree.m): the average number of links per node;<br>
[numConnComp](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numConnComp.m): find the number of connected components;<br>
[findConnComp](https://github.com/aeolianine/octave-networks-toolbox/blob/master/findConnComp.m): find the connected components in an undirected graph;<br>
[findConnCompI](https://github.com/aeolianine/octave-networks-toolbox/blob/master/findConnCompI.m): find the connected component to which a given node belongs to; <br>
[giantComponent](https://github.com/aeolianine/octave-networks-toolbox/blob/master/giantComponent.m): the largest connected component in a graph;<br>
[strongConnComp](https://github.com/aeolianine/octave-networks-toolbox/blob/master/strongConnComp.m): support function for the Tarjan algorithm;<br>
[tarjan](https://github.com/aeolianine/octave-networks-toolbox/blob/master/tarjan.m): find the strongly connected components in a directed graph;<br>
[graphComplement](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphComplement.m): graph on the same nodes as the original graph, but with inverted edges;<br>
[graphDual](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphDual.m): the inverted nodes-edges graph;<br>
[subgraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/subgraph.m): return the adjacency matrix of a subgraph, given a subset of nodes;<br>
[leafNodes](https://github.com/aeolianine/octave-networks-toolbox/blob/master/leafNodes.m): nodes that are adjacent to only one other node;<br>
[leafEdges](https://github.com/aeolianine/octave-networks-toolbox/blob/master/leafEdges.m): edges that are adjacent to only one other edge;<br>
[minSpanTree](https://github.com/aeolianine/octave-networks-toolbox/blob/master/minSpanTree.m): minimum spanning tree (Prim's algorithm);<br>
[DFS](https://github.com/aeolianine/octave-networks-toolbox/blob/master/DFS.m): depth-first-search, all shortest paths; <br>
[BFS](https://github.com/aeolianine/octave-networks-toolbox/blob/master/BFS.m): breath-first-search tree, given a start and a target node;<br>

<h3>Diagnostic routines</h3>

[isSimple](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isSimple.m): check whether a graph is simple, i.e. no self-loops, no multiple edges, undirected and unweighted;<br>
[isDirected](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isDirected.m): check whether a graph is directed;<br>
[isSymmetric](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isSymmetric.m): check whether a matrix is symmetric;<br>
[isConnected](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isConnected.m): check whether a graph is connected, i.e. there is a path from any node to any other node;<br>
[isWeighted](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isWeighted.m): check whether a graph has weighted links;<br>
[isRegular](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isRegular.m): check whether a graph is regular, i.e. every node has the same degree;<br>
[isComplete](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isComplete.m): check whether a graph is complete, i.e. every node has degree **n-1**;<br>
[isEulerian](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isEulerian.m): check whether a graph is Eulerian;<br>
[isTree](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isTree.m): check whether a graph is a tree;<br>
[isGraphic](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isGraphic.m): check whether a sequence of integers is graphic;<br>
[isBipartite](https://github.com/aeolianine/octave-networks-toolbox/blob/master/isBipartite.m): check whether a graph is bipartite;<br>

<h3>Centralities</h3>

[degrees](https://github.com/aeolianine/octave-networks-toolbox/blob/master/degrees.m): the number of links for every vertex;<br>
[rewire](https://github.com/aeolianine/octave-networks-toolbox/blob/master/rewire.m): degree-preserving random rewiring of edges;<br>
[rewireThisEdge](https://github.com/aeolianine/octave-networks-toolbox/blob/master/rewireThisEdge.m): degree-preserving random rewiring of a given edge;<br>
[rewireAssort](https://github.com/aeolianine/octave-networks-toolbox/blob/master/rewireAssort.m): degree-preserving random rewiring of edges with increasing assortativity;<br>
[rewireDisassort](https://github.com/aeolianine/octave-networks-toolbox/blob/master/rewireDisassort.m): degree-preserving random rewiring of edges with decreasing assortativity;<br>
[aveNeighborDeg](https://github.com/aeolianine/octave-networks-toolbox/blob/master/aveNeighborDeg.m): average neighbor degree for every vertex;<br>
[sortNodesBySumNeighborDegrees](https://github.com/aeolianine/octave-networks-toolbox/blob/master/sortNodesBySumNeighborDegrees.m): sort nodes first by degree, then by sum of the degrees of neighboring nodes;<br>
[sortNodesByMaxNeighborDegree](https://github.com/aeolianine/octave-networks-toolbox/blob/master/sortNodesByMaxNeighborDegree.m): sort nodes first by degree, then by the maximum degree of neighboring nodes;<br>
[closeness](https://github.com/aeolianine/octave-networks-toolbox/blob/master/closeness.m): the inverse of the sum of distances to all other nodes (for every node);<br>
[nodeBetweenness](https://github.com/aeolianine/octave-networks-toolbox/blob/master/nodeBetweenness.m): a node metric, proportional to the number of shortest paths going through that node;<br>
[nodeBetweennessFaster](https://github.com/aeolianine/octave-networks-toolbox/blob/master/nodeBetweennessFaster.m): a faster implementation of node betweenness;<br>
[edgeBetweenness](https://github.com/aeolianine/octave-networks-toolbox/blob/master/edgeBetweenness.m): an edge metric, proportional to the number of shortest paths going through an edge;<br>
[eigenCentrality](https://github.com/aeolianine/octave-networks-toolbox/blob/master/eigenCentrality.m): the eigenvector corresponding to the largest eigenvalue of the adjacency matrix;<br>
[clustCoeff](https://github.com/aeolianine/octave-networks-toolbox/blob/master/clustCoeff.m): clustering coefficient;<br>
[transitivity](https://github.com/aeolianine/octave-networks-toolbox/blob/master/transitivity.m): transitivity; <br>
[weightedClustCoeff](https://github.com/aeolianine/octave-networks-toolbox/blob/master/weightedClustCoeff.m): clustering coefficient for weighted graphs;<br>
[pearson](https://github.com/aeolianine/octave-networks-toolbox/blob/master/pearson.m): Pearson degree correlation;<br>
[pearsonW](https://github.com/aeolianine/octave-networks-toolbox/blob/master/pearsonW.m): Pearson degree correlation using matrix algebra only;<br>
[richClubMetric](https://github.com/aeolianine/octave-networks-toolbox/blob/master/richClubMetric.m): the density of links among nodes with nodal degree **k** or higher;<br>
[sMetric](https://github.com/aeolianine/octave-networks-toolbox/blob/master/sMetric.m): the sum of products of nodal degrees across all edges;<br>

<h3>Distances</h3>

[simpleDijkstra](https://github.com/aeolianine/octave-networks-toolbox/blob/master/simpleDijkstra.m): compute distances from a given node to all other nodes in the graph, without remembering the paths;<br>
[dijkstra](https://github.com/aeolianine/octave-networks-toolbox/blob/master/dijkstra.m): Dijkstra's algorithm: returns all node pairs' shortest distances, with their respective shortest paths;<br>
[shortestPathDP](https://github.com/aeolianine/octave-networks-toolbox/blob/master/shortestPathDP.m): shortest path algorithm using dynamic programming; returns the minimum weight path length and the route;<br>
[findAllShortestPaths](https://github.com/aeolianine/octave-networks-toolbox/blob/master/findAllShortestPaths.m): finding all shortest paths between two nodes, given a graph; <br>
[kneighbors](https://github.com/aeolianine/octave-networks-toolbox/blob/master/kneighbors.m): nodes exactly **k** links away from a given node (not necessarily along the shortest path)<br>
[kminNeighbors](https://github.com/aeolianine/octave-networks-toolbox/blob/master/kminNeighbors.m): nodes that are minimum **k** links away from a given node;<br>
[diameter](https://github.com/aeolianine/octave-networks-toolbox/blob/master/diameter.m): the maximum shortest path across all node pairs;<br>
[avePathLength](https://github.com/aeolianine/octave-networks-toolbox/blob/master/avePathLength.m): the average shortest path;<br>
[smoothDiameter](https://github.com/aeolianine/octave-networks-toolbox/blob/master/smoothDiameter.m): the number **d** at which a threshold fraction **p** of pairs of nodes are at distance at most **d**;<br>
[vertexEccentricity](https://github.com/aeolianine/octave-networks-toolbox/blob/master/vertexEccentricity.m): the vertex eccentricity of a node is deﬁned as the maximum distance to any other node;<br>
[graphRadius](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphRadius.m): the minimum vertex eccentricity;<br>
[distanceDistribution](https://github.com/aeolianine/octave-networks-toolbox/blob/master/distanceDistribution.m): the distribution of shortest paths in the graph;<br>

<h3>Simple motif routines</h3>

[numConnTriples](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numConnTriples.m): count the number of connected triples in a graph;<br>
[numCycles](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numCycles.m): calculate the number of independent cycles;<br>
[cycles3](https://github.com/aeolianine/octave-networks-toolbox/blob/master/cycles3.m): count all cycles of size 3 in the graph;<br>
[loops3rev2](https://github.com/aeolianine/octave-networks-toolbox/blob/master/loops3rev2.m): find all cycles of size 3, works for directed graphs; <br>
[cycles4](https://github.com/aeolianine/octave-networks-toolbox/blob/master/cycles4.m): count all cycles of size 4 in the graph;<br>
[cycle4nodes](https://github.com/aeolianine/octave-networks-toolbox/blob/master/cycle4nodes.m): return all 4-tuples of nodes that form cycles of size 4;<br>
[numStarMotifs](https://github.com/aeolianine/octave-networks-toolbox/blob/master/numStarMotifs.m): number of k-tuples that form a “star” subgraph, i.e. a hub node with (k−1) spokes;<br>

<h3>Graph construction models</h3>
[canonicalNets](https://github.com/aeolianine/octave-networks-toolbox/blob/master/canonicalNets.m): building simple graphs, such as trees and lattices;<br>
[kregular](https://github.com/aeolianine/octave-networks-toolbox/blob/master/kregular.m): build a k-regular graph, i.e. all nodes have **k** links;<br>
[randomGraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/randomGraph.m): the classic Erdős–Rényi model;<br>
[randomDirectedGraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/randomDirectedGraph.m): create a random directed graph;<br>
[graphFromDegreeSequence](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphFromDegreeSequence.m): construct a graph, given a degree sequence deterministically (the Havel-Hakimi algorithm);<br>
[randomGraphFromDegreeSequence](https://github.com/aeolianine/octave-networks-toolbox/blob/master/randomGraphFromDegreeSequence.m): construct a random graph, given a degree sequence;<br>
[randomGraphDegreeDist](https://github.com/aeolianine/octave-networks-toolbox/blob/master/randomGraphDegreeDist.m): construct a random graph, given a degree distribution;<br>
[randomModularGraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/randomModularGraph.m): a random graph with prescribed number of modules and different density of links within and between modules;<br>
[buildSmaxGraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/buildSmaxGraph.m): construct the graph with the maximum possible [s-metric](https://github.com/aeolianine/octave-networks-toolbox/blob/master/sMetric.m), given the degree sequence;<br>
[PriceModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/PriceModel.m): the Price citations growth model;<br>
[preferentialAttachment](https://github.com/aeolianine/octave-networks-toolbox/blob/master/preferentialAttachment.m): the preferential attachment growth model;<br>
[exponentialGrowthModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/exponentialGrowthModel.m): build a graph with an exponential degree distribution;<br>
[masterEquationGrowthModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/masterEquationGrowthModel.m): a generalized network growth model, based on the in-degree distribution;<br>
[newmanGastner](https://github.com/aeolianine/octave-networks-toolbox/blob/master/newmanGastner.m): a spatial distribution growth model;<br>
[fabrikantModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/fabrikantModel.m): yet another spatial distribution growth model;<br>
[DoddsWattsSabel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/DoddsWattsSabel.m): building randomized hierarchies;<br>
[nestedHierarchiesModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/nestedHierarchiesModel.m): building nested random hierarchies;<br>
[forestFireModel](https://github.com/aeolianine/octave-networks-toolbox/blob/master/forestFireModel.m): forest fire graph model by [Leskovec et al](http://arxiv.org/abs/physics/0603229);<br>

<h3>Modularity routines</h3>

[simpleSpectralPartitioning](https://github.com/aeolianine/octave-networks-toolbox/blob/master/simpleSpectralPartitioning.m): simple graph partitioning by sorting of the Fiedler vector;<br>
[newmanGirvan](https://github.com/aeolianine/octave-networks-toolbox/blob/master/newmanGirvan.m): a community finding algorithm which uses edge betweenness;<br>
[newmanEigenvectorMethod](https://github.com/aeolianine/octave-networks-toolbox/blob/master/newmanEigenvectorMethod.m): a community finding algorithm which uses an eigenvector to partition the nodes;<br>
[newmanCommFast](https://github.com/aeolianine/octave-networks-toolbox/blob/master/newmanCommFast.m): community finding algorithm which returns the modularity metric for every possible number of communities;<br>
[modularityMetric](https://github.com/aeolianine/octave-networks-toolbox/blob/master/modularityMetric.m): measure the strength of a given partition of the nodes of a graph;<br>
[louvainCommunityFinding](https://github.com/aeolianine/octave-networks-toolbox/blob/master/louvainCommunityFinding.m): the first phase of the [Louvain method](https://sites.google.com/site/findcommunities);<br>

<h3>Visualizing graphs</h3>
[pdfCdfRank](https://github.com/aeolianine/octave-networks-toolbox/blob/master/pdfCdfRank.m): frequency, cumulative density and rank distributions of a sequence of numbers; <br>
[dotMatrixPlot](https://github.com/aeolianine/octave-networks-toolbox/blob/master/dotMatrixPlot.m): matrix sparsity plots with different node orderings; <br>
[drawCircGraph](https://github.com/aeolianine/octave-networks-toolbox/blob/master/drawCircGraph.m): circular visual representation of a graph with nodes ordered by degree; <br>
[radialPlot](https://github.com/aeolianine/octave-networks-toolbox/blob/master/radialPlot.m): plotting nodes radially out from a center/root node (best for sparse graphs) <br>
[el2geom](https://github.com/aeolianine/octave-networks-toolbox/blob/master/el2geom.m): plot a graph given node coordinates with color-coding and thickness of edge weights<br>
[edgeL2cyto](https://github.com/aeolianine/octave-networks-toolbox/blob/master/edgeL2cyto.m): convert an edge list to simple [Cytoscape](http://cytoscape.org) text format;<br>

<h3>Linear algebra functions</h3>

[laplacianMatrix](https://github.com/aeolianine/octave-networks-toolbox/blob/master/laplacianMatrix.m): defined as the degree matrix minus the adjacency;<br>
[signlessLaplacian](https://github.com/aeolianine/octave-networks-toolbox/blob/master/signlessLaplacian.m): defined as the degree matrix plus the adjacency;<br>
[graphSpectrum](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphSpectrum.m): the list of eigenvalues of the Laplacian of the graph;<br>
[algebraicConnectivity](https://github.com/aeolianine/octave-networks-toolbox/blob/master/algebraicConnectivity.m): the second smallest eigenvalue of the Laplacian of the adjacency matrix of the graph;<br>
[fiedlerVector](https://github.com/aeolianine/octave-networks-toolbox/blob/master/fiedlerVector.m): the vector corresponding to the second smallest eigenvalue of the Laplacian matrix;<br>
[graphEnergy](https://github.com/aeolianine/octave-networks-toolbox/blob/master/graphEnergy.m):  the sum of the absolute values of (the real components of) the eigenvalues of 
the adjacency matrix;<br>

<h3>Auxiliary</h3>
[weightedRandomSample](https://github.com/aeolianine/octave-networks-toolbox/blob/master/weightedRandomSample.m): random sampling from a list with weights;<br>


<script type="text/javascript">

  var _gaq = _gaq || [];
  _gaq.push(['_setAccount', 'UA-7597435-1']);
  _gaq.push(['_trackPageview']);

  (function() {
    var ga = document.createElement('script'); ga.type = 'text/javascript'; ga.async = true;
    ga.src = ('https:' == document.location.protocol ? 'https://ssl' : 'http://www') + '.google-analytics.com/ga.js';
    var s = document.getElementsByTagName('script')[0]; s.parentNode.insertBefore(ga, s);
  })();

</script>