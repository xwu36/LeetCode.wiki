# Divide and Conquer
### Inversion Count
**Algorithm:**
```
If both B and C are sorted, then we can compute m in O(n) time!
Procedure that merges B and C and counts inversions between B and C at the same time
count = 0;
A = []; i = 1; j = 1
while i <= n1 or j <= n2
  if j > n2 or (i <= n1 and B[i] <= C[j]) then
     append B[i] to A; i = i + 1
     count = count + (j - 1)
  else
     append C[j] to A; j   j + 1
return (A; count)
```

***

### Closest Pair of Points
http://www.geeksforgeeks.org/closest-pair-of-points/

**Problem:**
```
We are given an array of n points in the plane, and the problem is to find out the closest pair of points in the array.
```
**Algorithm:**
```
1) Find the middle point in the sorted array, we can take P[n/2] as middle point.
2) Divide the given array in two halves. The first subarray contains points from P[0] to P[n/2]. 
The second subarray contains points from P[n/2+1] to P[n-1].
3) Recursively find the smallest distances in both subarrays. Let the distances be dl and dr. 
Find the minimum of dl and dr. Let the minimum be d.
4) From above 3 steps, we have an upper bound d of minimum distance. Now we need to consider the pairs such that one point in pair is from left half and other is from right half. 
Consider the vertical line passing through passing through P[n/2] and find all points whose x coordinate is closer than d to the middle vertical line. 
Build an array strip[] of all such points.
5) Sort the array strip[] according to y coordinates. This step is O(nLogn). It can be optimized to O(n) by recursively sorting and merging.
6) Find the smallest distance in strip[]. This is tricky. From first look, it seems to be a O(n^2) step, but it is actually O(n). 
It can be proved geometrically that for every point in strip, we only need to check at most 7 points after it (note that strip is sorted according to Y coordinate). 
See this for more analysis.
7) Finally return the minimum of d and distance calculated in above step (step 6)
```
**Code:**
```
public class ClosestPairofPoints {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int[][] P = {{2, 3}, {12, 30}, {40, 50}, {5, 12}, {12, 21}, {3, 41}, {2, 13}, {12, 23}, {41, 50}, {5, 11}, {12, 20}, {3, 10}, {12,11}};
		Arrays.sort(P, (a, b)->{
			return a[0] - b[0];
		});
	    System.out.println(closest(P, 0, P.length - 1));
	}
	
	public static double closest(int[][] P, int l, int r){
		if(l >= r) return Double.MAX_VALUE;
		if(l + 1 == r)
			return distance(P, l, r);
		int m = (r - l) / 2 + l;
		double dl = closest(P, l, m);
		double dr = closest(P, m + 1, r);
		double d = Math.min(dl, dr);
		List<Integer> tmp = new ArrayList<>();
		for(int i = l; i <= r; i++){
			if(Math.abs(P[i][0] - P[m][0]) <= d)
				tmp.add(i);
		}
		double dm = stripCloset(tmp, P, d);
		return Math.min(d, dm);
	}
	
	private static double stripCloset(List<Integer> tmp, int[][] P, double d) {
		// TODO Auto-generated method stub
		Collections.sort(tmp, (a, b)->{
			return P[a][1] - P[b][1];
		});
		double dm = Double.MAX_VALUE;
		for(int i = 0; i < tmp.size(); i++){
			for(int j = i + 1; j < tmp.size() && (P[j][1] - P[i][1] < d); j++){
				dm = Math.min(dm, distance(P, i, j));
			}
		}
		return dm;
	}

	public static double distance(int[][] P, int i, int j){
		return Math.sqrt(Math.pow(P[i][0] - P[j][0], 2) + Math.pow(P[i][1] - P[j][1], 2));
	}
}
```

***

### Counting Inversions Via Binary Search Tree (BST)
```
See Problem: 315. Count of Smaller Numbers After Self
We also can use merge sort to solve this problem. If all the numbers are unique, for each merge sort step, the increment is l1 for the right part. If we have duplicates, it is complicated.
```
***
### 450. Delete Node in a BST
**Problem:**
```
Given a root node reference of a BST and a key, delete the node with the given key in the BST. Return the root node reference (possibly updated) of the BST.

Basically, the deletion can be divided into two stages:

Search for a node to remove.
If the node is found, delete the node.
Note: Time complexity should be O(height of tree).

Example:

root = [5,3,6,2,4,null,7]
key = 3

    5
   / \
  3   6
 / \   \
2   4   7

Given key to delete is 3. So we find the node with value 3 and delete it.

One valid answer is [5,4,6,2,null,null,7], shown in the following BST.

    5
   / \
  4   6
 /     \
2       7

Another valid answer is [5,2,6,null,4,null,7].

    5
   / \
  2   6
   \   \
    4   7
```
**Algorithm:**
```
1. recursively find the node which is needed to be deleted.
2. if its left child is null, then return its right child.
   if its right child is null, then return its left child.
   if neither of its children is null, then first find the minimum number in its left subtree and then update its value,
   delete this minimum node by calling delete one more time.
```
**Code:**
```
class Solution {
    public TreeNode deleteNode(TreeNode root, int key) {
        if(root == null) return null;
        if(root.val > key){
            root.left = deleteNode(root.left, key);
        }else if(root.val < key){
            root.right = deleteNode(root.right, key);
        }else{
            if(root.left == null)
                return root.right;
            if(root.right == null)
                return root.left;
            root.val = getMin(root.right);
            root.right = deleteNode(root.right, root.val);
        }
        return root;
    }
    
    public int getMin(TreeNode root){
        int min = Integer.MAX_VALUE;
        while(root != null){
            min = Math.min(min, root.val);
            root = root.left;
        }
        return min;
    }
}
```
***

# Greedy:
### Kruskal’s Minimum Spanning Tree Algorithm
**Algorithm:**
```
1. Sort all the edges in non-decreasing order of their weight.
2. Pick the smallest edge. Check if it forms a cycle with the spanning tree formed so far. If cycle is not formed, include this edge. Else, discard it.
3. Repeat step#2 until there are (V-1) edges in the spanning tree.
```
**Code:**
```
public class Kruskals {

	public static void main(String[] args) {
		// TODO Auto-generated method stub
		int[][] edges = {{6, 7}, {2, 8}, {5, 6}, {1, 0}, {5, 2}, {6, 8}, {3, 2}, {7, 8}, {7, 0}, {2, 1}, {4, 3}, {4, 5}, {7, 1}, {5, 3}};
		int[] cost = {1, 2, 2, 4, 4, 6, 7, 7, 8, 8, 9, 10, 11, 14};
		int V = 9;
		int E = cost.length;
		kruskalMST(edges, cost, V, E);
	}

	public static void kruskalMST(int[][] edges, int[] cost, int V, int E){
		int[] parents = new int[V];
		for(int i = 0; i < V; i++)
			parents[i] = i;
		PriorityQueue<int[]> Q = new PriorityQueue<>((a, b)->{return a[0] - b[0];});
		for(int k = 0; k < E; k++)
			Q.add(new int[]{cost[k], k});
		while(Q.size() > 0){
			int k = Q.poll()[1];
			int i = edges[k][0];
			int j = edges[k][1];
			int ip = find(parents, i);
			int jp = find(parents, j);
			if(ip != jp){
				System.out.println(i + " -- " + j + " == " + cost[k]);
				parents[ip] = jp;
			}
		}
	}
	
	public static int find(int[] parents, int i){
		if(parents[i] == i)
			return i;
		return find(parents, parents[i]);
	}
}
```

***

### Prim's Algorithm
**Algorithm:**
```
1) Create a set mstSet that keeps track of vertices already included in MST.
2) Assign a key value to all vertices in the input graph. Initialize all key values as INFINITE. Assign key value as 0 for the first vertex so that it is picked first.
3) While mstSet doesn’t include all vertices
….a) Pick a vertex u which is not there in mstSet and has minimum key value.
….b) Include u to mstSet.
….c) Update key value of all adjacent vertices of u. To update the key values, iterate through all adjacent vertices. For every adjacent vertex v, if weight of edge u-v is less than the previous key value of v, update the key value as weight of u-v
```
**Code:**
```
s  <- arbitrary vertex in G
S <- empty; d(s) = 0 and d(v) = infi for every v belongs to V \ {s}
Q <- empty heap, for each v belongs to V: Q:insert(v; d(v))
while S != V, do
  u <- Q.extract_min()
  S.add(u)
  for each v belongs to V / S such that (u, v) = E
     if w(u, v) < d(v) then
        d(v) <- w(u; v), Q.decrease_key(v, d(v))
        pi(v) <- u
return {(u, pi(u))| u belongs to V \ {s}}
```

***

### Dijkstra’s shortest path algorithm

**Note:**

```
Reason for Considering Single Source Shortest Paths Problem
We do not know how to solve s-t shortest path problem more
eciently than solving single source shortest path problem
Dijkstra's algorithm if we have negative edges!
```

**Algorithm:**

```
1) Create a Min Heap of size V where V is the number of vertices in the given graph. Every node of min heap contains vertex number and distance value of the vertex.
2) Initialize Min Heap with source vertex as root (the distance value assigned to source vertex is 0). The distance value assigned to all other vertices is INF (infinite).
3) While Min Heap is not empty, do following
…..a) Extract the vertex with minimum distance value node from Min Heap. Let the extracted vertex be u.
…..b) For every adjacent vertex v of u, check if v is in Min Heap. If v is in Min Heap and distance value is more than weight of u-v plus distance value of u, then update the distance value of v.
```

**Code:**
```
S <- empty; d(s) = 0 and d(v) = infi for every v belongs to V \ {s}
Q <- empty heap, for each v belongs to V: Q:insert(v; d(v))
while S != V, do
  u <- Q.extract_min()
  S.add(u)
  for each v belongs to V / S such that (u, v) = E
     if d(u) + w(u, v) < d(v) then
        d(v) <- d(u) + w(u, v), Q.decrease_key(v, d(v))
        pi(v) <- u
return (pi, d)
```

***

# Dynamic Programming
### Edit Distance with Insertions and Deletions
**Algorithm:**
```
Obs. #OPs = length(A) + length(B) - 2  length(LCS(A, B))
```

***
### Bellman–Ford Algorithm
**Problem:**
```
Given a graph and a source vertex src in graph, find shortest paths from src to all vertices in the given graph. 
The graph may contain negative weight edges.
```
**Algorithm:**
```
1) This step initializes distances from source to all vertices as infinite and distance to source itself as 0. Create an array dist[] of size |V| with all values as infinite except dist[src] where src is source vertex.

2) This step calculates shortest distances. Do following |V|-1 times where |V| is the number of vertices in given graph.
…..a) Do following for each edge u-v
………………If dist[v] > dist[u] + weight of edge uv, then update dist[v]
………………….dist[v] = dist[u] + weight of edge uv

3) This step reports if there is a negative weight cycle in graph. Do following for each edge u-v
……If dist[v] > dist[u] + weight of edge uv, then “Graph contains negative weight cycle”
```
Code:
```
    void BellmanFord(Graph graph,int src)
    {
        int V = graph.V, E = graph.E;
        int dist[] = new int[V];
 
        // Step 1: Initialize distances from src to all other
        // vertices as INFINITE
        for (int i=0; i<V; ++i)
            dist[i] = Integer.MAX_VALUE;
        dist[src] = 0;
 
        // Step 2: Relax all edges |V| - 1 times. A simple
        // shortest path from src to any other vertex can
        // have at-most |V| - 1 edges
        for (int i=1; i<V; ++i)
        {
            for (int j=0; j<E; ++j)
            {
                int u = graph.edge[j].src;
                int v = graph.edge[j].dest;
                int weight = graph.edge[j].weight;
                if (dist[u]!=Integer.MAX_VALUE &&
                    dist[u]+weight<dist[v])
                    dist[v]=dist[u]+weight;
            }
        }
 
        // Step 3: check for negative-weight cycles.  The above
        // step guarantees shortest distances if graph doesn't
        // contain negative weight cycle. If we get a shorter
        //  path, then there is a cycle.
        for (int j=0; j<E; ++j)
        {
            int u = graph.edge[j].src;
            int v = graph.edge[j].dest;
            int weight = graph.edge[j].weight;
            if (dist[u] != Integer.MAX_VALUE &&
                dist[u]+weight < dist[v])
              System.out.println("Graph contains negative weight cycle");
        }
        printArr(dist, V);
    }
```

***
### Floyd Warshall Algorithm
**Problem：**
```
The Floyd Warshall Algorithm is for solving the All Pairs Shortest Path problem. The problem is to find shortest distances between every pair of vertices in a given edge weighted directed Graph.
```
**Algorithm:**
```
We initialize the solution matrix same as the input graph matrix as a first step. Then we update the solution matrix by considering all vertices as an intermediate vertex. The idea is to one by one pick all vertices and update all shortest paths which include the picked vertex as an intermediate vertex in the shortest path. When we pick vertex number k as an intermediate vertex, we already have considered vertices {0, 1, 2, .. k-1} as intermediate vertices. For every pair (i, j) of source and destination vertices respectively, there are two possible cases.
1) k is not an intermediate vertex in shortest path from i to j. We keep the value of dist[i][j] as it is.
2) k is an intermediate vertex in shortest path from i to j. We update the value of dist[i][j] as dist[i][k] + dist[k][j].
```
**Code:**
```
    void floydWarshall(int graph[][])
    {
        int dist[][] = new int[V][V];
        int i, j, k;
 
        /* Initialize the solution matrix same as input graph matrix.
           Or we can say the initial values of shortest distances
           are based on shortest paths considering no intermediate
           vertex. */
        for (i = 0; i < V; i++)
            for (j = 0; j < V; j++)
                dist[i][j] = graph[i][j];
 
        /* Add all vertices one by one to the set of intermediate
           vertices.
          ---> Before start of a iteration, we have shortest
               distances between all pairs of vertices such that
               the shortest distances consider only the vertices in
               set {0, 1, 2, .. k-1} as intermediate vertices.
          ----> After the end of a iteration, vertex no. k is added
                to the set of intermediate vertices and the set
                becomes {0, 1, 2, .. k} */
        for (k = 0; k < V; k++)
        {
            // Pick all vertices as source one by one
            for (i = 0; i < V; i++)
            {
                // Pick all vertices as destination for the
                // above picked source
                for (j = 0; j < V; j++)
                {
                    // If vertex k is on the shortest path from
                    // i to j, then update the value of dist[i][j]
                    if (dist[i][k] + dist[k][j] < dist[i][j])
                        dist[i][j] = dist[i][k] + dist[k][j];
                }
            }
        }
 
        // Print the shortest distance matrix
        printSolution(dist);
    }
```

***
### Matrix Chain Multiplication
**Problem:**
```
Given a sequence of matrices, find the most efficient way to multiply these matrices together. 
The problem is not actually to perform the multiplications, but merely to decide in which order to perform the multiplications.

  Input: p[] = {40, 20, 30, 10, 30}   
  Output: 26000  
  There are 4 matrices of dimensions 40x20, 20x30, 30x10 and 10x30.
  Let the input 4 matrices be A, B, C and D.  The minimum number of 
  multiplications are obtained by putting parenthesis in following way
  (A(BC))D --> 20*30*10 + 40*20*10 + 40*10*30

  Input: p[] = {10, 20, 30, 40, 30} 
  Output: 30000 
  There are 4 matrices of dimensions 10x20, 20x30, 30x40 and 40x30. 
  Let the input 4 matrices be A, B, C and D.  The minimum number of 
  multiplications are obtained by putting parenthesis in following way
  ((AB)C)D --> 10*20*30 + 10*30*40 + 10*40*30

  Input: p[] = {10, 20, 30}  
  Output: 6000  
  There are only two matrices of dimensions 10x20 and 20x30. So there 
  is only one way to multiply the matrices, cost of which is 10*20*30
```
**Algorithm:**
```
Similar as Burst Balloon problem.
take num[k] as the last dimension which needed to be removed.
```
**Code:**
```
public static int MatrixChainOrder(int[] p){
		if(p == null || p.length == 0)
			return 0;
		int n = p.length;
		int[][] dp = new int[n][n];
		for(int l = 2; l < n; l++){
			for(int i = 0; i + l < n; i++){
				int j = i + l;
				dp[i][j] = Integer.MAX_VALUE;
				for(int k = i + 1; k < j; k++){
					dp[i][j] = Math.min(dp[i][j], dp[i][k] + dp[k][j] + p[i] * p[j] * p[k]);
				}
			}
		}
		return dp[0][n - 1];
	}
```