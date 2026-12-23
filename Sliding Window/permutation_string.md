[Problem Link](https://leetcode.com/problems/permutation-in-string/)

```
class Solution {
    public boolean checkInclusion(String s1, String s2) {
        int count1[]=new int[26];
        int count2[]=new int[26];
        if(s1.length()>s2.length()){
            return false;
        }
        for(int i=0;i<s1.length();i++){
            count1[s1.charAt(i)-'a']++;
            count2[s2.charAt(i)-'a']++;
        }
        if(Arrays.equals(count1,count2)){
            return true;
        }
        int l=0;
        for(int i=s1.length();i<s2.length();i++){
            count2[s2.charAt(i)-'a']++;
            count2[s2.charAt(l)-'a']--;
            l++;
            if(Arrays.equals(count1,count2)){
                return true;
            }
        }
        return false;
    }
}
```
