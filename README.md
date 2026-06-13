# Airplane Routing Optimization

A collection of graph algorithms applied to airline route networks, solving real-world routing and connectivity problems for airports represented as a weighted graph.

## Algorithms Implemented

### 1. Dijkstra's Algorithm
Finds the shortest (cheapest) path between two airports using a greedy approach on a weighted graph, where edge weights represent travel cost.

### 2. Kruskal's Algorithm
Computes the Minimum Spanning Tree (MST) of the airport network — determining the minimum number of flight routes needed to keep all airports connected at the lowest total cost.

### 3. Floyd-Warshall Algorithm
Computes all-pairs shortest paths, allowing any passenger to find the cheapest route between any two airports in the network.

### 4. Bellman-Ford Algorithm
A dynamic programming-based shortest path algorithm, capable of handling graphs with negative edge weights and detecting negative cycles.

## Tech Stack
- Python
- NetworkX (graph construction and representation)
- Matplotlib (graph visualization)
- NumPy (distance matrix operations for Floyd-Warshall)

## Use Case
Models an airline's route network as a weighted graph where nodes represent airports and edges represent flight costs/distances. The algorithms help answer:
- What's the cheapest route between two airports? (Dijkstra, Floyd-Warshall)
- What's the minimum set of routes to keep the network fully connected? (Kruskal)
- How to find shortest paths even with variable/negative cost adjustments? (Bellman-Ford)

## How to Run
Open `Airplane_Routing_Optimization_Algorithms.ipynb` in Jupyter or Google Colab and run all cells sequentially.

## Future Improvements
- Integrate real-world flight data (e.g., OpenFlights dataset)
- Add visualization of computed routes on the graph
- Compare algorithm performance on larger networks
