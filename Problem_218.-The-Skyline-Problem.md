A city's skyline is the outer contour of the silhouette formed by all the buildings in that city when viewed from a distance. Now suppose you are given the locations and height of all the buildings as shown on a cityscape photo (Figure A), write a program to output the skyline formed by these buildings collectively (Figure B).

 Buildings  Skyline Contour
The geometric information of each building is represented by a triplet of integers [Li, Ri, Hi], where Li and Ri are the x coordinates of the left and right edge of the ith building, respectively, and Hi is its height. It is guaranteed that 0 ≤ Li, Ri ≤ INT_MAX, 0 < Hi ≤ INT_MAX, and Ri - Li > 0. You may assume all buildings are perfect rectangles grounded on an absolutely flat surface at height 0.

For instance, the dimensions of all buildings in Figure A are recorded as: [ [2 9 10], [3 7 15], [5 12 12], [15 20 10], [19 24 8] ] .

The output is a list of "key points" (red dots in Figure B) in the format of [ [x1,y1], [x2, y2], [x3, y3], ... ] that uniquely defines a skyline. A key point is the left endpoint of a horizontal line segment. Note that the last key point, where the rightmost building ends, is merely used to mark the termination of the skyline, and always has zero height. Also, the ground in between any two adjacent buildings should be considered part of the skyline contour.

For instance, the skyline in Figure B should be represented as:[ [2 10], [3 15], [7 12], [12 0], [15 10], [20 8], [24, 0] ].

Notes:

The number of buildings in any input list is guaranteed to be in the range [0, 10000].
The input list is already sorted in ascending order by the left x position Li.
The output list must be sorted by the x position.
There must be no consecutive horizontal lines of equal height in the output skyline. For instance, [...[2 3], [4 5], [7 5], [11 5], [12 7]...] is not acceptable; the three lines of height 5 should be merged into one in the final output as such: [...[2 3], [4 5], [12 7], ...]

```
Explanation:
https://www.youtube.com/results?search_query=skyline+problem
if it is a starting point, we reformat it as [x, -h]
if it is an ending point, we reformat it as [y, h]
if it is a starting point, we push it into heap, if it is an ending point, we remove it from heap. if the top value of the heap is changed, we memorize this point and current height as skyline point [cur.x, top.h]
for heap, removing an element from it takes O(n), to speed up, we can use treeMap instead.
take care of three cases
```

```
code:
class Solution {
    public List<int[]> getSkyline(int[][] buildings) {
        List<int[]> res = new ArrayList<>();
        List<int[]> height = new ArrayList<>();
        for(int[] b : buildings){
            height.add(new int[]{b[0], -b[2]});
            height.add(new int[]{b[1], b[2]});
        }
        Collections.sort(height, (a, b)->{
            if(a[0] == b[0])
                return a[1] - b[1];
            return a[0] - b[0];
        });
        TreeMap<Integer, Integer> heap = new TreeMap<Integer, Integer>((a, b) -> {
            return b - a;
        });
        heap.put(0, 1);
        int pre = 0;
        for(int[] h : height){
            if(h[1] < 0){
                heap.put(-h[1], heap.getOrDefault(-h[1], 0) + 1);
            }else{
                if(heap.get(h[1]) == 1)
                    heap.remove(h[1]);
                else
                    heap.put(h[1], heap.get(h[1]) - 1);
            }
            int cur = heap.firstKey();
            if(pre != cur){
                res.add(new int[]{h[0], cur});
                pre = cur;
            }
        }
        return res;
    }
}
```