[Problem Link]{https://takeuforward.org/practice/dsa/subsets-i}

```
class Solution {
    List<Integer> li=new ArrayList<>();
    void find(int arr[],int indx,int sum){
        if(indx>=arr.length){
            li.add(sum);
            return;
        }
        find(arr,indx+1,sum);
        find(arr,indx+1,sum+arr[indx]);
        return;
    }
    public List<Integer> subsetSums(int[] arr) {
        //your code goes here
        find(arr,0,0);
        return li;
    }
}
```
