Given an array with n objects colored red, white or blue, sort them so that objects of the same color are adjacent, with the colors in the order red, white and blue.

Here, we will use the integers 0, 1, and 2 to represent the color red, white, and blue respectively.

Note:
You are not suppose to use the library's sort function for this problem.
```
code:
class Solution {
    public void sortColors(int[] nums) {
        int n = nums.length;
        if(n == 0)
            return;
        int l = 0, r = n - 1;
        for(int i = 0; i <= r; i++){
            if(nums[i] == 0){
                nums[i] = nums[l];
                nums[l] = 0;
                l++;
            }
            if(nums[i] == 2){
                nums[i] = nums[r];
                nums[r] = 2;
                r--;
                i--;
            }
        }
    }
}
```