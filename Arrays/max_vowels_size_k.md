
```
import java.util.*;

public class practice {
   public static void main(String args[]) {
    String s="abcidf";
    int k=3;
    HashSet<Character> hs=new HashSet<>();
    hs.add('a');
    hs.add('e');
    hs.add('i');
    hs.add('o');
    hs.add('u');
    int maxcount=0;
    int count=0;
    int l=0;
    for(int i=0;i<s.length();i++){
        if(hs.contains(s.charAt(i))){
            count++;
        }
        if(i-l+1>k){
            if(hs.contains(s.charAt(l))){
                count--;
            }
            l++;
        }
        maxcount=Math.max(maxcount,count);
    }
       System.out.println(maxcount);
   }
}
```
