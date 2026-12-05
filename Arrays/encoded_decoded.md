

```
import java.util.*;

public class practice {
   public static void main(String args[]) {
      String arr[]={"hello","world","java"};
      StringBuilder sb=new StringBuilder();
      for(String s:arr){
          sb.append(s.length()).append('#').append(s);
      }
       System.out.println("encoded  "+sb.toString());
      List<String> li=new ArrayList<>();
      int i=0;
      String s=sb.toString();
      while(i<s.length()){
          int j=i;
          while(s.charAt(j)!='#'){
              j++;
          }
          int len=Integer.parseInt(s.substring(i,j));
          String newone=s.substring(j+1,j+len+1);
          li.add(newone);
          i=j+len+1;
      }
       System.out.println(li);
   }
}
```
