
[Problem Link](https://www.geeksforgeeks.org/problems/inorder-traversal/1)

```
/* Structure of Binary Tree Node
class Node {
    int data;
    Node left, right;
    Node(int item){
        data = item;
        left = right = null;
    }
}*/

class Solution {
    public ArrayList<Integer> inOrder(Node root) {
     Node node=root;
     ArrayList<Integer> li=new ArrayList<>();
     Stack<Node> st=new Stack<>();
     while(true){
         if(node!=null){
             st.push(node);
             node=node.left;
         }
         else{
             if(st.isEmpty()){
                 break;
             }
             node=st.pop();
             li.add(node.data);
             node=node.right;
         }
     }
     return li;
    }
}
```
