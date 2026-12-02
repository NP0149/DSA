```
import java.util.*;

public class pac {

    public static void main(String args[]) {
       int arr[]={3,1,3,4,2};
       for(int i=0;i<arr.length;i++){
           int indx=Math.abs(arr[i])-1;
           if(arr[indx]<0){
               System.out.println(indx+1);
               break;
           }
           else{
               arr[indx]=-arr[indx];
           }
       }
        for(int i=0;i<arr.length;i++){
            System.out.print(arr[i]+" ");
        }
    }
}
```
