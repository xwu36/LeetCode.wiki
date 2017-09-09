Given a list of words (without duplicates), please write a program that returns all concatenated words in the given list of words.

A concatenated word is defined as a string that is comprised entirely of at least two shorter words in the given array.
```
Example:
Input: ["cat","cats","catsdogcats","dog","dogcatsdog","hippopotamuses","rat","ratcatdogcat"]

Output: ["catsdogcats","dogcatsdog","ratcatdogcat"]

Explanation: "catsdogcats" can be concatenated by "cats", "dog" and "cats"; 
 "dogcatsdog" can be concatenated by "dog", "cats" and "dog"; 
"ratcatdogcat" can be concatenated by "rat", "cat", "dog" and "cat".
```
Note:
The number of elements of the given array will not exceed 10,000
The length sum of elements in the given array will not exceed 600,000.
All the input string will only include lower case letters.
The returned elements order does not matter.

```
Explanation:
Using Trie
Note: every time we return true or false for recursive call so that if there is one possible concatenation way we can find
for a word, we don't need to explore the other ways.
```
```
code:
class Solution {
    private List<String> list = new ArrayList<String>();
    public List<String> findAllConcatenatedWordsInADict(String[] words) {
        Trie tree = new Trie();
        tree.buildTree(words);
        for(String word : words)
            if(tree.searchTree(word, 0))
                list.add(word);
        return list;
    }
    
    class TrieNode{
        private TrieNode[] children = new TrieNode[26];
        private String word = null;
        private int len = 0;
    }
    
    class Trie{
        TrieNode root = new TrieNode();
        
        public void buildTree(String[] words){
            for(String word: words){
                TrieNode node = root;
                for(int i = 0; i < word.length(); i++){
                    int cur = word.charAt(i) - 'a';
                    if(node.children[cur] == null)
                        node.children[cur] = new TrieNode();
                    node = node.children[cur];
                }
                node.word = word;
                node.len = word.length();
            }  
        }
        
        public boolean searchTree(String word, int sp){
            TrieNode node = root;
            for(int i = sp; i < word.length(); i++){
                int cur = word.charAt(i) - 'a';
                if(node.children[cur] == null)
                    return false;
                node = node.children[cur];
                if(node.word != null){
                    if(i == word.length() - 1 && node.len != word.length()){
                        return true;
                    }else
                        if(searchTree(word, i + 1))
                            return true;
                }
            }
            return false;
        }
    }
}
```