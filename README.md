This notebook implements the Part B workflow for recommending new roads on synthetic networks. 
It simulates daily trips, computes travel-cost savings (“benefits”) from candidate roads, and selects the top-k roads using a greedy strategy. 
The notebook reproduces the study items R2–R5:
R2: Fixed 5-node graph, f = 0.6, k = 2.
R3: Random graph with N = 60, edge probability p = 0.005, f = 0.6
R4: Same graph as R3, higher shrinkage factor f = 0.8
R5: double the R3 connectivity, resimulate, and compare benefit change
