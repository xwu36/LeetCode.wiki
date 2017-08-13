Given an unsorted array return whether an increasing subsequence of length 3 exists or not in the array.

```
public class Solution {
    public boolean increasingTriplet(int[] nums) {
        int num1 = Integer.MAX_VALUE;
        int num2 = Integer.MAX_VALUE;
        for(int i = 0; i < nums.length; i++){
            if(nums[i] <= num1)
                num1 = nums[i];
            else if(nums[i] <= num2)
                num2 = nums[i];
            else
                return true;
        }
        return false;
    }
}
```