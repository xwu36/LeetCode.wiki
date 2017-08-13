### Problem Next Permutation
We need to find the next lexicographic permutation of the given list of numbers than the number formed by the given array.
https://leetcode.com/problems/next-permutation/solution/
```
public class Solution {
    public void nextPermutation(int[] nums) {
        int i = nums.length - 2;
        while (i >= 0 && nums[i + 1] <= nums[i]) {
            i--;
        }
        if (i >= 0) {
            int j = nums.length - 1;
            while (j >= 0 && nums[j] <= nums[i]) {
                j--;
            }
            swap(nums, i, j);
        }
        reverse(nums, i + 1);
    }

    private void reverse(int[] nums, int start) {
        int i = start, j = nums.length - 1;
        while (i < j) {
            swap(nums, i, j);
            i++;
            j--;
        }
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```
### Permutation
```
public class Solution {
    List<List<Integer>> res = new ArrayList<List<Integer>>();
    public List<List<Integer>> permuteUnique(int[] nums) {
        Arrays.sort(nums);
        dfs(nums, 0);
        return res;
    }
    
    private void dfs(int[] arr, int sp){
        if(sp == arr.length - 1){
            List<Integer> tmp = new ArrayList<Integer>();
            for(int num : arr) tmp.add(num);
            res.add(tmp);
            return;
        }
        for(int i = sp; i < arr.length; i++){
            //if(i != sp && arr[i] == arr[sp])
                //continue;
            swap(arr, sp, i);
            dfs(arr.clone(), sp + 1);
        }
    }
    
    private void swap(int[] arr, int i, int j){
        int tmp = arr[i];
        arr[i] = arr[j];
        arr[j] = tmp;
    }
}
```
Combination II, Subset II, Three Sum, Four Sum

if condition: if(i != sp && arr[i] == arr[i - 1]) continue;