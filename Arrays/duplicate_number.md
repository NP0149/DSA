[Problem Link](https://takeuforward.org/practice/dsa/find-the-duplicate-number)



```
class Solution {
    public int findDuplicate(int[] arr) {
       for(int i=0;i<arr.length;i++){
        int indx=Math.abs(arr[i]);
        if(arr[indx-1]<0){
            return indx;
        }
        else{
            arr[indx-1]=-arr[indx-1];
        }
       }
       return -1;
    }
}
```
