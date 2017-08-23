```
Implement regular expression matching with support for '.' and '*'.

'.' Matches any single character.
'*' Matches zero or more of the preceding element.

The matching should cover the entire input string (not partial).

The function prototype should be:
bool isMatch(const char *s, const char *p)

Some examples:
isMatch("aa","a") → false
isMatch("aa","aa") → true
isMatch("aaa","aa") → false
isMatch("aa", "a*") → true
isMatch("aa", ".*") → true
isMatch("ab", ".*") → true
isMatch("aab", "c*a*b") → true
```
Explanation:
```
   f[i][j]: if s[0..i-1] matches p[0..j-1]
   if p[j - 1] != '*'
      f[i][j] = f[i - 1][j - 1] && s[i - 1] == p[j - 1]
   if p[j - 1] == '*', denote p[j - 2] with x
      f[i][j] is true iff any of the following is true
      1) "x*" repeats 0 time and matches empty: f[i][j - 2]
      2) "x*" repeats >= 1 times and matches "x*x": s[i - 1] == x && f[i - 1][j]
      * '.' matches any single character

initial state: 
//a*b*c*aaa
//101010100

if p[j - 1] == '*'
//aaa
//aaaa*
if(*) doesn't count, opt[i][j-2], which means (aaa = aaa|a*|)
if(*) counts, s[i] == t[j - 1] or t[j - 1] == '.', which means(aa|a| == aaa|a| or aa|a| == aaa|.|)
let the result be true, iff aa == aaaa*, which is opt[i - 1][j].
the reason why it is not opt[i - 1][j - 1] is because we don't know the value of *, which means we don't know how many x we have. 
it could be zero(aaa = aaa*), it could be three(aaa = a*). 
So for this case, we have s[i - 1] == x && opt[i - 1][j]
```