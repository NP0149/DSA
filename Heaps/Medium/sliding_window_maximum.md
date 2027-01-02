[Problem Link](https://takeuforward.org/practice/dsa/sliding-window-maximum)


```
class Solution {
    public int[] maxSlidingWindow(int[] arr, int k) {
    Deque<Integer> dq=new ArrayDeque();
    int n=arr.length;
    int ans[]=new int[n-k+1];
    int indx=0;
    for(int i=0;i<arr.length;i++)
    {
        if(!dq.isEmpty() && i-dq.peekFirst()>=k){
          dq.pollFirst();
        }
        while(!dq.isEmpty() && arr[dq.peekLast()]<=arr[i]){
            dq.pollLast();
        }
        dq.offerLast(i);
        if(i>=k-1){
          ans[indx]=arr[dq.peekFirst()];
          indx++;
        }
    }
    return ans;
    }
}


```
