[Problem Link](https://leetcode.com/problems/remove-duplicates-from-sorted-list/submissions/2223189449/?utm_source=chatgpt.com)


```
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode prev=head;
        ListNode dummy=new ListNode(-1);
        if(head==null || head.next==null){
            return head;
        }
        ListNode tail=dummy;
        ListNode temp=head;
        while(temp!=null){
            if(tail==dummy){
                tail.next=head;
                tail=tail.next;
            }
            else{
                if(temp.val!=tail.val){
                    tail.next=temp;
                    tail=tail.next;
                }
            }
           temp=temp.next;
        }
        tail.next=null;
        return dummy.next;
    }
}
```
