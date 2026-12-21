[Problem Link](https://leetcode.com/problems/find-if-path-exists-in-graph/description/)

```
class Solution {
    public boolean validPath(int n, int[][] edges, int src, int dest) {
        List<List<Integer>> li=new ArrayList<>();
        for(int i=0;i<n;i++){
            li.add(new ArrayList<>());
        }
        for(int i=0;i<edges.length;i++){
            int u=edges[i][0];
            int v=edges[i][1];
            li.get(u).add(v);
            li.get(v).add(u);
        }
        Queue<Integer> q=new LinkedList<>();
        q.add(src);
        while(!q.isEmpty()){
            int node=q.poll();
            for(int num:li.get(node)){
                if(num==dest){
                    return true;
                }
                q.add(num);
            }
        }
        return false;
    }
}
```
