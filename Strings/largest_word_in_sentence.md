
```
import java.util.*;

public class practice {
    public static void main(String args[]) {
        String s = "Java is a powerful programming language";
        String parts[]=s.trim().split("\\s+");
        int maxlen=0;
        String word="";
        for(int i=0;i<parts.length;i++){
            int len=parts[i].length();
            if(len>maxlen){
                word=parts[i];
                maxlen=len;
            }
        }
        System.out.println(word);
    }
}
```
