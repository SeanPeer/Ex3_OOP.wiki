In order to check run time complexity of certain features,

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
