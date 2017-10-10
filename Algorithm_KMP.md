The KMP matching algorithm uses degenerating property (pattern having same sub-patterns appearing more than once in the pattern) of the pattern and improves the worst case complexity to O(n). The basic idea behind KMP’s algorithm is: whenever we detect a mismatch (after some matches), we already know some of the characters in the text of next window. We take advantage of this information to avoid matching the characters that we know will anyway match. Let us consider below example to understand this.
```
explanation:
https://www.youtube.com/watch?v=KG44VoDtsAA
```
```
code:
    public int[] KMP(String s) {
        int n = s.length();
        int[] match = new int[n];
        Arrays.fill(match, -1);
        int j = -1;
        for(int i = 1; i < n; i++){
            while(j >= 0 && s.charAt(i) != s.charAt(j + 1)) j = match[j];
            if(s.charAt(i) == s.charAt(j + 1)) j++;
            match[i] = j;
        }
        return match;
    }
```

```
code:
class Solution {
    public int strStr(String haystack, String needle) {
        int m = haystack.length();
        int n = needle.length();
        if(n == 0)
            return 0;
        int[] match = KMP(needle);
        int j = -1;
        for(int i = 0; i < m; i++){
            while(j >= 0 && haystack.charAt(i) != needle.charAt(j + 1)) j = match[j];
            if(haystack.charAt(i) == needle.charAt(j + 1)) j++;
            if(j == n - 1) return i - n + 1;
        }
        return -1;
        
    }
    
    public int[] KMP(String s) {
        int n = s.length();
        int[] match = new int[n];
        Arrays.fill(match, -1);
        int j = -1;
        for(int i = 1; i < n; i++){
            while(j >= 0 && s.charAt(i) != s.charAt(j + 1)) j = match[j];
            if(s.charAt(i) == s.charAt(j + 1)) j++;
            match[i] = j;
        }
        return match;
    }
}
```