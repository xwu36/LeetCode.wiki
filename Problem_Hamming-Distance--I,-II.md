### 461. Hamming Distance
**Problem:**
```
The Hamming distance between two integers is the number of positions at which the corresponding bits are different.

Given two integers x and y, calculate the Hamming distance.

Note:
0 ≤ x, y < 231.

Example:

Input: x = 1, y = 4

Output: 2

Explanation:
1   (0 0 0 1)
4   (0 1 0 0)
       ↑   ↑

The above arrows point to positions where the corresponding bits are different.
```
**Algorithm:**
```
do XOR, and then shift to right one bit by one bit
```
***
### Total Hamming Distance
```
The Hamming distance between two integers is the number of positions at which the corresponding bits are different.

Now your job is to find the total Hamming distance between all pairs of the given numbers.

Example:
Input: 4, 14, 2

Output: 6

Explanation: In binary representation, the 4 is 0100, 14 is 1110, and 2 is 0010 (just
showing the four bits relevant in this case). So the answer will be:
HammingDistance(4, 14) + HammingDistance(4, 2) + HammingDistance(14, 2) = 2 + 2 + 2 = 6.
Note:
Elements of the given array are in the range of 0 to 10^9
Length of the array will not exceed 10^4.
```
**Algorithm:**
```
For each bit, all we need to know is how many one we have and how many zero we have,
The result is (#1 * #0) (bit 1) + (#1 * #0) (bit 2) + (#1 * #0) (bit 3) + ... + (#1 * #0) (bit 32)
```
**Code:**
```
class Solution {
    public int totalHammingDistance(int[] nums) {
        int n = nums.length;
        int res = 0;
        for(int i = 0; i < 32; i++){
            int one = 0;
            for(int num : nums){
                one += (num >> i) & 1;
            }
            int zero = n - one;
            res += zero * one;
        }
        return res;
    }
}
```