# kadanes algorithm

[Problem Link](https://leetcode.com/problems/maximum-subarray/description/?envType=study-plan-v2&envId=top-interview-150)

```
class Solution {
    public int maxSubArray(int[] arr) {
        int n=arr.length;
        int maxsum=Integer.MIN_VALUE;
        int sum=0;
        if(arr.length==1){
            return arr[0];
        }
        for(int i=0;i<n;i++){
              sum+=arr[i];
               maxsum=Math.max(maxsum,sum);
              if(sum<0){
                sum=0;
              }
        }
        return maxsum;
    }
}
```

# Complexties

Time:O(n);

Space:O(1);


```
import java.lang.classfile.constantpool.IntegerEntry;
import java.util.*;

public class practice {
   public static void main(String args[]){
       int arr[]={-3,2,4,-1,5,7};
       int maxsum=Integer.MIN_VALUE;
       int sum=0;
       int start=-1;
       int l=0;
       int end=-1;
       for(int i=0;i<arr.length;i++){
           sum+=arr[i];
           if(sum<arr[i]){
               sum=arr[i];
               start=i;
           }
           if(maxsum<sum){
               maxsum=sum;
               end=i;
           }
       }
       for(int i=start;i<=end;i++){
           System.out.print(arr[i]+" ");
       }
       System.out.println();
       System.out.println(maxsum);
   }

}
```
