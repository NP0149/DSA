[Problem Link](https://www.geeksforgeeks.org/problems/union-of-two-sorted-arrays-1587115621/1)


```
class Solution {
    public static ArrayList<Integer> findUnion(int a[], int b[]) {
        // code here
        ArrayList<Integer> li=new ArrayList<>();
        int i=0;
        int j=0;
        while(i<a.length && j<b.length){
            int val;
            if(a[i]<b[j]){
                val=a[i++];
            }
            else if(a[i]>b[j]){
                val=b[j++];
            }
            else{
                val=a[i];
                i++;
                j++;
            }
            if(li.isEmpty() || li.get(li.size()-1)!=val){
                li.add(val);
            } 
        }
        while(i<a.length){
            if(li.isEmpty() || li.get(li.size()-1)!=a[i]){
            li.add(a[i]);
            }
            i++;
        }
        while(j<b.length){
            if(li.isEmpty() || li.get(li.size()-1)!=b[j]){
            li.add(b[j]);
            }
            j++;
        }
        return li;
    }
}

```
