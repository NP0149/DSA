# Optimised

[Problem Link](https://www.geeksforgeeks.org/problems/print-anagrams-together/1)

```
import java.util.*;

public class practice {
   public static void main(String args[]) {
    String arr[]={"eat","tea","tan","ate","nat","bat"};
    HashMap<String,List<String>> hm=new HashMap<>();
    for(String s:arr){
        int freq[]=new int[26];
        for(int i=0;i<s.length();i++){
            freq[s.charAt(i)-'a']++;
        }
        StringBuilder sb=new StringBuilder();
        for(int i=0;i<26;i++){
            char ch=(char)freq[i];
            sb.append(ch);
        }
        hm.putIfAbsent(sb.toString(),new ArrayList<String>());
        hm.get(sb.toString()).add(s);
    }
    for(String key:hm.keySet()){
        System.out.println(hm.get(key));
    }
   }
}
```
```
class Solution {
    public List<List<String>> groupAnagrams(String[] arr) {
        HashMap<String,List<String>> hm=new HashMap<>();
       for(String s:arr){
         char ch[]=s.toCharArray();
         Arrays.sort(ch);
         String newstring=new String(ch);
         hm.putIfAbsent(newstring,new ArrayList<>());
         hm.get(newstring).add(s);
       }
       List<List<String>> li=new ArrayList<>();
       for(List<String> al:hm.values()){
        li.add(al);
       }
       return li;
    }
}
```





```
class Solution {
    boolean find(String s,String t){
        char s1[]=s.toCharArray();
        char s2[]=t.toCharArray();
        Arrays.sort(s1);
        Arrays.sort(s2);
        if(s1.length!=s2.length){
            return false;
        }
        for(int i=0;i<s1.length;i++){
            if(s1[i]!=s2[i]){
                return false;
            }
        }
        return true;
    }
    public List<List<String>> groupAnagrams(String[] str) {
        int visited[]=new int[str.length];
        List<List<String>> ans=new ArrayList<>();
        for(int i=0;i<str.length;i++){
            if(visited[i]!=1){
                List<String> li=new ArrayList<>();
                li.add(str[i]);
                for(int j=i+1;j<str.length;j++){
                    if(visited[j]!=1){
                    if(find(str[i],str[j])){
                        visited[i]=1;
                        visited[j]=1;
                        li.add(str[j]);
                    }
                    }
                }
                ans.add(li);
            }
        }
        return ans;
    }
}
```
