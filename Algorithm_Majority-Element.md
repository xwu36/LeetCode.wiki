# Moore’s Voting Algorithm

The algorithm for first phase that works in O(n) is known as Moore’s Voting Algorithm. Basic idea of the algorithm is if we cancel out each occurrence of an element e with all the other elements that are different from e then e will exist till end if it is a majority element.

findCandidate(a[], size)

See Problem #169. Majority Element

1.  Initialize index and count of majority element
     maj_index = 0, count = 1

2.  Loop for i = 1 to size – 1
    (a) If a[maj_index] == a[i]
          count++  (b) Else
        count--;(c) If count == 0
          maj_index = i;
          count = 1

3.  Return a[maj_index]

```
public int majorityElement(int[] nums) {
    int count = 1;
    int candidate = nums[0];
    for(int i = 1; i < nums.length; i++){
        if(candidate == nums[i])
            count++;
        else
            count--;
        if(count == 0){
            count = 1;
            candidate = nums[i];
        }
    }
    return candidate;
}
```
### Problem #229. Majority Element II

Given an integer array of size n, find all elements that appear more than ⌊ n/3 ⌋ times. The algorithm should run in linear time and in O(1) space.

```
public List<Integer> majorityElement(int[] nums) {
    List<Integer> res = new ArrayList<>();
    int count1 = 0, count2 = 0, candidate1 = 0, candidate2 = -1;
    for(int n : nums){
        if(n == candidate1) count1++;
        else if(n == candidate2) count2++;
        else if (count1 == 0){
            candidate1 = n;
            count1 = 1;
        }else if (count2 == 0){
            candidate2 = n;
            count2 = 1;
        }else {
            count1--;
            count2--;
        }
    }
    count1 = 0;
    count2 = 0;
    for(int n : nums){
        if(candidate1 == n) count1++;
        if(candidate2 == n) count2++;
    }
    if(count1 > nums.length / 3)
        res.add(candidate1);
    if(count2 > nums.length / 3)
        res.add(candidate2);
    return res;
}
```


