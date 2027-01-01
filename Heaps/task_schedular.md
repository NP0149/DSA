

[Problem Link](https://takeuforward.org/practice/dsa/task-scheduler)


```
class Solution {
    public int leastInterval(char[] arr, int n) {
      
    int freq[]=new int[26];
    for(int i=0;i<arr.length;i++){
        char ch=arr[i];
        freq[ch-'A']++;
    }
    PriorityQueue<Integer> pq=new PriorityQueue<>((a,b)->Integer.compare(b,a));
    for(int i=0;i<26;i++){
        if(freq[i]>0){
            pq.offer(freq[i]);
        }
    }
    int time=0;
    while(!pq.isEmpty()){
        List<Integer> li=new ArrayList<>();
        for(int i=0;i<=n;i++){
            int count=0;
            if(!pq.isEmpty()){
                count=pq.poll();
                  count--;
               if(count>0){
                li.add(count);
               }
            }
            time++;
            if(pq.isEmpty() && li.isEmpty()){
                break;
            }
        }
        int indx=0;
        while(indx<li.size()){
            pq.offer(li.get(indx));
            indx++;
        }
    }
    return time;

    }
}
```
