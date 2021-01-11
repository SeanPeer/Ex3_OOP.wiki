In order to check run time complexity of certain features, <br />
we must use unittesting to calculate the run time of a specific test function.

## in python:
```python

import unittest

class Testing(unittest.TestCase):
  
  def test_load(self):
    
    G_10_80_0 = '../data/G_10_80_0.json'
    
    algo = GraphAlgo()
    algo.load_from_json(G_10_80_0)

```

## in networkx:
to load a graph from json, using networkX, we must read the json file, <br />
and then fill two lists, nodes and edges. <br />
where nodes is a list of id's or keys, [0, 1, 2, ... , n] <br />
and edges is a list of tuples as follows: [(src, dest, w), (src2, dest2, w2), ... , (src_m, dest_m, w_m)]
```python

import unittest
import networkx as nx

class Testing(unittest.TestCase):
  
  def test_load(self):
    
    G_10_80_0 = '../data/G_10_80_0.json'

    nodes = []
    edges = []

    with open(G_10_80_0) as f:
      data = json.load(f)

    for n in data['Nodes']:
      nodes.append(n['id'])

    for e in data['Edges']:
      edges.append((e['src'], e['dest'], e['w']))

    nx_graph = nx.DiGraph()
    nx_graph .add_nodes_from(nodes)
    nx_graph .add_weighted_edges_from(edges)
```

## in java:
in order to check run time in java, we will use a simple solution. <br />
simply calculate the time difference between our logic executions.
```java
long start = System.currentTimeMillis();

//execute logic in between
dw_graph_algorithms graph_ = new DWGraph_Algo();
String file_path = "./data/G_10_80_0.json";
System.out.println(graph_.load(file_path));

long end = System.currentTimeMillis();
System.out.println("DEBUG: Logic execution took " + (end - start) + " MilliSeconds");
```