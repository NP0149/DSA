[Problem Link](https://takeuforward.org/practice/dsa/binary-subarrays-with-sum)

```
 class Solution {
    int find(int arr[],int target){
        if(target<0){
            return 0;
        }
        int sum=0;
        int l=0;
        int count=0;
        for(int i=0;i<arr.length;i++){
        sum+=arr[i];
         while(sum>target){
            sum-=arr[l];
            l++;
         }
         count+=i-l+1;
        }
     return count;
    }
    public int numSubarraysWithSum(int[] arr, int target) {
       return find(arr,target)-find(arr,target-1);
    }
}
```
