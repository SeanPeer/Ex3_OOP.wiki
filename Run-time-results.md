## results

the results are saved in a txt file as a json format. <br />
data in the file is split by the following logic:

```bash
- "Algo load"
- "Algo shortest path"
- "Algo scc"
- "networkx load"
- "networkx shortest path"
- "Java load"
- "Java shortest path"
- "Java scc"
```
each result line is labeld according to where the test came from. <br/>
files are traveresed in this order:
```python

file_list = [G_10_80_0, G_100_800_0, G_1000_8000_0, G_10000_80000_0, G_20000_160000_0, G_30000_240000_0,
             G_10_80_1, G_100_800_1, G_1000_8000_1, G_10000_80000_1, G_20000_160000_1, G_30000_240000_1,
             G_10_80_2, G_100_800_2, G_1000_8000_2, G_10000_80000_2, G_20000_160000_2, G_30000_240000_2]

```

## visual comparison

using matplotlib we can show each element's runtime, segmented by files.
![picture](images/python_SXXm5rVZrW.png)