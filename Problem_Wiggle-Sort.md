### Problem #280. Wiggle Sort
Given an unsorted array nums, reorder it in-place such that nums[0] <= nums[1] >= nums[2] <= nums[3]....

For example, given nums = [3, 5, 2, 1, 6, 4], one possible answer is [1, 6, 2, 5, 3, 4].
```
code:
class Solution {
    public void wiggleSort(int[] nums) {
        int n = nums.length;
        if(n == 0)
            return;
        for(int i = 0; i < n - 1; i++){
            if((i % 2 == 0 && nums[i] > nums[i + 1])
               || (i % 2 == 1 && nums[i] < nums[i + 1])){
                swap(nums, i, i + 1);
            }
        }
    }
    
    private void swap(int[] nums, int i, int j){
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```

### Problem #324. Wiggle Sort II

Given an unsorted array nums, reorder it such that nums[0] < nums[1] > nums[2] < nums[3]....

Example:
(1) Given nums = [1, 5, 1, 1, 6, 4], one possible answer is [1, 4, 1, 5, 1, 6]. 

(2) Given nums = [1, 3, 2, 2, 3, 1], one possible answer is [2, 3, 1, 3, 1, 2].

Note:
You may assume all input has valid answer.

Follow Up:
Can you do it in O(n) time and/or in-place with O(1) extra space?

```
public class Solution {
    public void wiggleSort(int[] nums) {
        Arrays.sort(nums);
        int[] copy = Arrays.copyOf(nums, nums.length);
        int smallEndIndex = (nums.length+1)/2-1;
        int largeEndIndex = nums.length-1;
        for(int i = 0; i < nums.length; i++){
            nums[i] = i % 2 == 0? copy[smallEndIndex - i / 2] : copy[largeEndIndex-i/2];
        }
        return;
    }
}
```
```
class Solution {
   public void wiggleSort(int[] nums) {
        int median = findKthLargest(nums, (nums.length + 1) / 2);
        int n = nums.length;

        int left = 0, i = 0, right = n - 1;

        while (i <= right) {

            if (nums[newIndex(i,n)] > median) {
                swap(nums, newIndex(left++,n), newIndex(i++,n));
            }
            else if (nums[newIndex(i,n)] < median) {
                swap(nums, newIndex(right--,n), newIndex(i,n));
            }
            else {
                i++;
            }
        }


    }

    private int newIndex(int index, int n) {
        return (1 + 2*index) % (n | 1);
    }
    
    public int findKthLargest(int[] nums, int k) {
        int n = nums.length;
        if(n == 0 || k > n)
            return 0;
        int l = 0;
        int r = n - 1;
        while(l <= r){
            int m = partition(nums, l, r);
            if(m == k - 1) return nums[m];
            else if(m < k)
                l = m + 1;
            else 
                r = m - 1;
        }
        return -1;
    }
    
    public int partition(int[] nums, int l, int r){
        int j = l + 1;
        for(int i = l + 1; i <= r; i++){
            if(nums[i] >= nums[l]){
                swap(nums, i, j);
                j++;
            }
        }
        swap(nums, l, j - 1);
        return j - 1;
    }
    
    public void swap(int[] nums, int i, int j){
        int tmp = nums[i];
        nums[i] = nums[j];
        nums[j] = tmp;
    }
}
```