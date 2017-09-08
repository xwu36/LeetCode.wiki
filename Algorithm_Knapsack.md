# Knapsack Problem
### 1. Knapsack Problem
Given weights and values of n items, put these items in a knapsack of capacity W to get the maximum total value in the knapsack. In other words, given two integer arrays val[0..n-1] and wt[0..n-1] which represent values and weights associated with n items respectively. Also given an integer W which represents knapsack capacity, find out the maximum value subset of val[] such that sum of the weights of this subset is smaller than or equal to W. You cannot break an item, either pick the complete item, or don’t pick it (0-1 property).

1) Optimal Substructure:
To consider all subsets of items, there can be two cases for every item: (1) the item is included in the optimal subset, (2) not included in the optimal set.
Therefore, the maximum value that can be obtained from n items is max of following two values.
1) Maximum value obtained by n-1 items and W weight (excluding nth item).
2) Value of nth item plus maximum value obtained by n-1 items and W minus weight of the nth item (including nth item).

If weight of nth item is greater than W, then the nth item cannot be included and case 1 is the only possibility.

```
// Returns the maximum value that can be put in a knapsack of capacity W
private static int knapSack(int W, int wt[], int val[], int n) {
	// array to store final result
	// dp[i] stores the profit with KnapSack capacity "i"
	int[] dp = new int[W + 1];

	// iterate through all items
	for (int i = 0; i < n; i++)
		// traverse dp array from right to left
		for (int j = W; j >= wt[i]; j--)
			dp[j] = Math.max(dp[j], val[i] + dp[j - wt[i]]);
	/*
	 * above line finds out maximum of dp[j](excluding ith element value)
	 * and val[i] + dp[j-wt[i]] (including ith element value and the profit
	 * with "KnapSack capacity - ith element weight")
	 */
	return dp[W];
}
```
Time complexity of this naive recursive solution is exponential (nW).
### 2. Coin change problem
You are given coins of different denominations and a total amount of money amount. 

> Note:
> You may assume that you have an infinite number of each kind of coin.
1. Write a function to compute the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

See Problem #322. Coin Change

Example 1:
coins = [1, 2, 5], amount = 11
return 3 (11 = 5 + 5 + 1)

Example 2:
coins = [2], amount = 3
return -1.

```
public static int coinChangeMin(int[] coins, int amount){
	int[] opt = new int[amount + 1];
	Arrays.fill(opt, Integer.MAX_VALUE - 1);
	opt[0] = 0;
	for(int i = 0; i < coins.length; i++){
		for(int j = coins[i]; j < opt.length; j++){
			opt[j] = Math.min(opt[j], opt[j - coins[i]] + 1);
		}
	}
	return opt[amount] == Integer.MAX_VALUE - 1 ? -1 : opt[amount];
}
```

2. Write a function to compute the most number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

Example 1:
coins = [1, 2, 5], amount = 11
return 11 (11 = 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1 + 1)

Example 2:
coins = [2], amount = 3
return -1.

```
public static int coinChangeMax(int[] coins, int amount){
	int[] opt = new int[amount + 1];
	Arrays.fill(opt, Integer.MIN_VALUE);
	opt[0] = 0;
	for(int i = 0; i < coins.length; i++){
		for(int j = coins[i]; j < opt.length; j++){
			opt[j] = Math.max(opt[j], opt[j - coins[i]] + 1);
		}
	}
	return opt[amount] < 0 ? -1 : opt[amount];
}
```

> Note:
> You may assume that you only have a finite number of given coins.
1. Write a function to compute the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

See Problem #416. Partition Equal Subset Sum

Example 1:
coins = [1, 2, 2, 2, 5], amount = 7
return 2 (7 = 2 + 5)

Example 2:
coins = [2], amount = 3
return -1.

```
public static int coinChangeOnceMin(int[] coins, int amount){
	int[] opt = new int[amount + 1];
	Arrays.fill(opt, Integer.MAX_VALUE - 1);
	opt[0] = 0;
	for(int i = 0; i < coins.length; i++){
		for(int j = opt.length - 1; j >= coins[i]; j--){
			opt[j] = Math.min(opt[j], opt[j - coins[i]] + 1);
		}
	}
	return opt[amount] == Integer.MAX_VALUE - 1 ? -1 : opt[amount];
}
```

2. Write a function to compute the most number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1.

See Problem #474. Ones and Zeroes

Example 1:
coins = [1, 2, 2, 2, 5], amount = 7
return 4 (7 = 2 + 2 + 2 + 1)

Example 2:
coins = [2], amount = 3
return -1.

```
public static int coinChangeMax(int[] coins, int amount){
        int[] opt = new int[amount + 1];
	Arrays.fill(opt, Integer.MIN_VALUE);
	opt[0] = 0;
	for(int i = 0; i < coins.length; i++){
		for(int j = opt.length - 1; j >= coins[i]; j--){
			opt[j] = Math.max(opt[j], opt[j - coins[i]] + 1);
		}
	}
	return opt[amount] < 0 ? -1 : opt[amount];
}
```
### Coin Change 2 （Not Knapsack Problem, but code is similar）
You are given coins of different denominations and a total amount of money. Write a function to compute the number of combinations that make up that amount. You may assume that you have infinite number of each kind of coin.

Input: amount = 5, coins = [1, 2, 5]
Output: 4
Explanation: there are four ways to make up the amount:
5=5
5=2+2+1
5=2+1+1+1
5=1+1+1+1+1
```
    public int change(int amount, int[] coins) {
        int[] counter = new int[amount + 1];
        counter[0] = 1;
        for(int i = 0; i < coins.length; i++){
            for(int j = coins[i]; j <= amount; j++){
                counter[j] += counter[j - coins[i]];
            }
        }
        return counter[amount];
    }
```
### Combination Sum IV （Not Knapsack Problem, but code is similar）
Given an integer array with all positive numbers and no duplicates, find the number of possible combinations that add up to a positive integer target.

nums = [1, 2, 3]
target = 4

The possible combination ways are:
(1, 1, 1, 1)
(1, 1, 2)
(1, 2, 1)
(1, 3)
(2, 1, 1)
(2, 2)
(3, 1)
```
    public int combinationSum4(int[] coins, int amount) {
        int[] opt = new int[amount + 1];
        opt[0] = 1;
        for(int i = 1; i < opt.length; i++){
            for(int j = 0; j < coins.length; j++){
                if(i >= coins[j])
                    opt[i] += opt[i - coins[j]];
            }
        }
        return opt[amount];
    }
```
### Problem #416. Partition Equal Subset Sum
### Problem #474. Ones and Zeroes

