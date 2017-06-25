# Problem #53. Maximum Subarray

Find the contiguous subarray within an array (containing at least one number) which has the largest sum.

For example, given the array [-2,1,-3,4,-1,2,1,-5,4], the contiguous subarray [4,-1,2,1] has the largest sum = 6.

### 1. Kadane's algorithm
Kadane's algorithm begins with a simple inductive question: if we know the maximum subarray sum ending at position i, what is the maximum subarray sum ending at position i+1? The answer turns out to be relatively straightforward: either the maximum subarray sum ending at position i+1 includes the maximum subarray sum ending at position i as a prefix, or it doesn't. Thus, we can compute the maximum subarray sum ending at position i for all positions i by iterating once over the array. As we go, we simply keep track of the maximum sum we've ever seen. 
```
public int maxSubArray(int[] A) {
        int maxSoFar=A[0], maxEndingHere=A[0];
        for (int i=1;i<A.length;++i){
        	maxEndingHere= Math.max(maxEndingHere+A[i],A[i]);
        	maxSoFar=Math.max(maxSoFar, maxEndingHere);	
        }
        return maxSoFar;
}
```

### 2. DP solution
```
public int maxSubArray(int[] A) {
        int n = A.length;
        int[] dp = new int[n];//dp[i] means the maximum subarray ending with A[i];
        dp[0] = A[0];
        int max = dp[0];
        
        for(int i = 1; i < n; i++){
            dp[i] = A[i] + (dp[i - 1] > 0 ? dp[i - 1] : 0);
            max = Math.max(max, dp[i]);
        }
        
        return max;
}
```

# Problem. Max Sum of Subarray No Larger Than K

Find the contiguous subarray within an array (containing at least one number) which has the largest sum which should be at most K.
For example, given the array [-2,1,-3,4,-1,2,1,-5,4], and K = 5, the contiguous subarray [4,-1,2] has the largest sum = 5.
```
private int best_cumulative_sum(int ar[], int k){
	TreeSet<Integer> mySet = new TreeSet<Integer>();
	mySet.add(0);
	int best = Integer.MIN_VALUE, cum = 0;
	for(int i = 0; i < ar.length; i++){
		cum += ar[i];
		Integer key = mySet.ceiling(cum - k);
		if(key != null) best = Math.max(best, cum - key);
		mySet.add(cum);
	}
	return best;
}
```


