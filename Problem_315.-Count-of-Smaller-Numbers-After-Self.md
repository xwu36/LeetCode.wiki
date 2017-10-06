You are given an integer array nums and you have to return a new counts array. The counts array has the property where counts[i] is the number of smaller elements to the right of nums[i].

Example:

Given nums = [5, 2, 6, 1]
```
To the right of 5 there are 2 smaller elements (2 and 1).
To the right of 2 there is only 1 smaller element (1).
To the right of 6 there is 1 smaller element (1).
To the right of 1 there is 0 smaller element.
```
Return the array [2, 1, 1, 0].

```
code:
class Solution {
    private Integer[] arr;
    public List<Integer> countSmaller(int[] nums) {
        int n = nums.length;
        if(n == 0)
            return new ArrayList<>();
        arr = new Integer[n];
        TreeCountNode root = new TreeCountNode(n - 1, nums[n - 1], 0);
        for(int i = n - 2; i >= 0; i--){
            insertNode(root, nums[i], i, 0);
        }
        traverse(root);
        return (List<Integer>) Arrays.asList(arr);
    }
    
    public void insertNode(TreeCountNode root, int val, int index, int init){
        if(root.val == val){
            root.index.add(index);
            root.count.add(init + root.leftNum - root.count.size());
            root.leftNum++;
            return;
        }else if(root.val > val){
            root.leftNum++;
            if(root.left != null)
                insertNode(root.left, val, index, init);
            else
                root.left = new TreeCountNode(index, val, init);
        }else{
            if(root.right != null)
                insertNode(root.right, val, index, init + root.leftNum);
            else
                root.right = new TreeCountNode(index, val, init + root.leftNum);
        }
    }
    
    public void traverse(TreeCountNode root){
        if(root == null) return;
        for(int i = 0; i < root.count.size(); i++)
            arr[root.index.get(i)] = root.count.get(i);
        traverse(root.left);
        traverse(root.right);
    }
    
}

class TreeCountNode{
    TreeCountNode left;
    TreeCountNode right;
    List<Integer> count = new ArrayList<>();
    List<Integer> index = new ArrayList<>();
    int leftNum = 1;
    int val = -1;
    TreeCountNode(int index, int val, int init){
        this.count.add(init);
        this.index.add(index);
        this.val = val;
    }
}
```