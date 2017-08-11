### 5. Longest Palindromic Substring
### 647. Palindromic Substrings
> start from each index and extend to the left and the right for both odd and even length.
***
### 131. Palindrome Partitioning
Given a string s, partition s such that every substring of the partition is a palindrome.
> DFS. For the checking condition, rather than using (new StringBuilder(s)).reverse().toString().equals(s), it's more efficient to use two pointers to check its validation.
### 132. Palindrome Partitioning II
Given a string s, partition s such that every substring of the partition is a palindrome.
Return the minimum cuts needed for a palindrome partitioning of s.
For example, given s = "aab",
Return 1 since the palindrome partitioning ["aa","b"] could be produced using 1 cut.
```
  public int minCut(String s) {
        if(s.length() == 0)
            return 0;
        int[] c = new int[s.length() + 1];
        for(int i = 0; i <= s.length(); i++)
            c[i] = i - 1;
        for(int i = 0; i < s.length(); i++){
            for(int a = i,b = i; a >= 0 && b < s.length() && s.charAt(a) == s.charAt(b); a--, b++) 
                c[b + 1] = Math.min(c[b + 1], 1 + c[a]);
            for(int a = i,b = i + 1; a >= 0 && b < s.length() && s.charAt(a) == s.charAt(b); a--, b++) 
                c[b + 1] = Math.min(c[b + 1], 1 + c[a]);
        }
        return c[s.length()];
    }
```
***
### 234. Palindrome Linked List
> SOLUTION: reverse the linked list and split it into 2 halves.
***
### 266. Palindrome Permutation
Given a string, determine if a permutation of the string could form a palindrome.
For example,
"code" -> False, "aab" -> True, "carerac" -> True.
> SOLUTION: Use set
### 267. Palindrome Permutation II
Given a string s, return all the palindromic permutations (without duplicates) of it. Return an empty list if no palindromic permutation could be form.
For example:
Given s = "aabb", return ["abba", "baab"].
Given s = "abc", return [].
> SOLUTION: Split the input evenly, and generate all permutations(II) and concatenate it with its reverse string.
***
### 336. Palindrome Pairs 
Given a list of unique words, find all pairs of distinct indices (i, j) in the given list, so that the concatenation of the two words, i.e. words[i] + words[j] is a palindrome.
> SOLUTION: Trie
### 516. Longest Palindromic Subsequence
> SOLUTION: LCS
