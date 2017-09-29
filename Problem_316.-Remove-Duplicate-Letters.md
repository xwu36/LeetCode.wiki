Given a string which contains only lowercase letters, remove duplicate letters so that every letter appear once and only once. You must make sure your result is the smallest in lexicographical order among all possible results.
```
Example:
Given "bcabc"
Return "abc"

Given "cbacdcbc"
Return "acdb"
```
```
code:
class Solution {
    public String removeDuplicateLetters(String s) {
        int n = s.length();
        if(n == 0)
            return "";
        TreeMap<Character, List<Integer>> map = new TreeMap<>();
        for(int i = 0; i < n; i++){
            if(map.get(s.charAt(i)) == null)
                map.put(s.charAt(i), new ArrayList<>());
            map.get(s.charAt(i)).add(i);
        }
        int size = map.size();
        StringBuilder sb = new StringBuilder();
        int pre = -1;
        while(size-- != 0){
            char next = '#';
            int target = 0;
            for(char cur : map.keySet()){
                target = map.get(cur).get(-Collections.binarySearch(map.get(cur), pre) - 1);
                int acc = 0;
                for(char tmp : map.keySet()){
                    if(tmp == cur) continue;
                    List<Integer> list = map.get(tmp);
                    if(list.get(list.size() - 1) > target)
                        acc++;
                }
                if(acc == size){
                    pre = target;
                    sb.append(cur);
                    next = cur;
                    break;
                }
            }
            map.remove(next);
        }
        return sb.toString();
    }
}
```
