
[Problem]{https://takeuforward.org/practice/dsa/top-k-frequent-elements}

```

class Solution {
    public int[] topKFrequent(int[] arr, int k) {
        // Your code goes here
        HashMap<Integer,Integer> hm=new HashMap<>();
        for(int i=0;i<arr.length;i++){
            hm.put(arr[i],hm.getOrDefault(arr[i],0)+1);
        }
        int newarr[][]=new int[hm.size()][2];
        int i=0;
        for(int num:hm.keySet()){
            newarr[i][0]=num;
            newarr[i][1]=hm.get(num);
            i++;
        }
        Arrays.sort(newarr,(a,b)->Integer.compare(b[1],a[1]));
        int ans[]=new int[k];
        for(int t=0;t<ans.length;t++){
            ans[t]=newarr[t][0];
        }
        return ans;
    }
}
```
