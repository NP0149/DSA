# Remove element from the last

[Problem Link](https://leetcode.com/problems/remove-nth-node-from-end-of-list/)


```
class Solution {
    ListNode reverse(ListNode head){
        if(head==null || head.next==null){
            return head;
        }
        ListNode prev=null;
        ListNode curr=head;
        ListNode nextnode=head;
        while(nextnode!=null){
            nextnode=curr.next;
            curr.next=prev;
            prev=curr;
            curr=nextnode;
        }
        return prev;
    }
    ListNode remove_node(ListNode head,int n){
        int i=1;
        ListNode temp=head;
        if(n==1){
            return head.next;
        }
        while(i<n-1 && temp!=null){
            temp=temp.next;
            i++;
        }
        if(temp==null || temp.next==null){
            return head;
        }
        temp.next=temp.next.next;
        return head;
    }
    public ListNode removeNthFromEnd(ListNode head, int n) {
       head=reverse(head);
       head=remove_node(head,n);
       head=reverse(head);
       return head;
    }
}
```
```
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
       int count=0;
       ListNode temp=head;
       while(temp!=null){
        count++;
        temp=temp.next;
       } 
       if(n==count){
         return head.next;
       }
     ListNode prev=head;
     int i=0;
     temp=head;
     while(i<count-n){
        i++;
        prev=temp;
        temp=temp.next;
     }
     prev.next=temp.next;
     return head;
    }
}
```

# Approach-I

1) at first we need to create a dummy node ,which points to head
   
2)we need to consider two pointers first and second,and intially both should point to dummy 

3)we need to traverse n+1 times with first node 

4)after that unill first node reaches null,we need to move second pointer

5)second.next=second.next.next

```
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     int val;
 *     ListNode next;
 *     ListNode() {}
 *     ListNode(int val) { this.val = val; }
 *     ListNode(int val, ListNode next) { this.val = val; this.next = next; }
 * }
 */
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode temp=head;
        ListNode dummy=new ListNode(0);
        dummy.next=head;
        ListNode first=dummy;
        ListNode second=dummy;
        for(int i=0;i<=n;i++){
            first=first.next;
        }
        while(first!=null){
            first=first.next;
            second=second.next;
        }
        second.next=second.next.next;
        return dummy.next;
    }
}
```

# Complexity Analysis

Time:O(L)//length of the linked list

Space:O(1)
