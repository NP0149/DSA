[Problem Link](https://takeuforward.org/practice/dsa/reverse-ll-in-group-of-given-size-k)


```
/*Definition of singly linked list:
class ListNode {
    int val;
    ListNode next;

    ListNode() {
        val = 0;
        next = null;
    }

    ListNode(int data1) {
        val = data1;
        next = null;
    }

    ListNode(int data1, ListNode next1) {
        val = data1;
        next = next1;
    }
}
 */

class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        if(head==null || head.next==null)
        {
            return head;
        }
     ListNode temp=head;
     int count=0;
     while(temp!=null && count<k){
        temp=temp.next;
        count++;
     }
     if(count<k){
       return head;
     }
     ListNode prev=null;
     ListNode curr=head;
     ListNode nextnode=head;
     for(int i=0;i<k;i++){
        nextnode=curr.next;
        curr.next=prev;
        prev=curr;
        curr=nextnode;
     }
    head.next=reverseKGroup(curr,k);
    return prev;
    }
}
```
