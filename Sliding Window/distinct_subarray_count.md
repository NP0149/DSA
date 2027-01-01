[Problem Link](https://takeuforward.org/practice/dsa/distinct-numbers-in-each-subarray?sidebar=0)

## distinct count of elements in the same size k

```
class Solution {
    public List<Integer> distinctNumbers(int[] arr, int k) {
        // Your code goes here
        List<Integer> li=new ArrayList<>();
        HashMap<Integer,Integer> hm=new HashMap<>();
        int l=0;
        for(int i=0;i<arr.length;i++){
            hm.put(arr[i],hm.getOrDefault(arr[i],0)+1);
            if(i-l+1>k){
                int val=hm.get(arr[l]);
                val=val-1;
                if(val==0){
                    hm.remove(arr[l]);
                }
                else{
                    hm.put(arr[l],val);
                }
                l++;
            }
            if(i-l+1==k){
                li.add(hm.size());
            }
        }
        return li;
    }
}

```
