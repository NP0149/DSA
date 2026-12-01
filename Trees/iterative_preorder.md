[Problem Link](https://www.geeksforgeeks.org/problems/preorder-traversal/1)

```
/* Structure of Tree Node
class Node {
    int data;
    Node left;
    Node right;

    Node(int data) {
        this.data = data;
        left = right = null;
    }
}*/

class Solution {
    public ArrayList<Integer> preOrder(Node root) {
       ArrayList<Integer> li=new ArrayList<>();
       if(root==null){
           return li;
       }
       Stack<Node> st=new Stack<>();
       st.push(root);
       while(!st.isEmpty()){
           root=st.pop();
           li.add(root.data);
             if(root.right!=null){
               st.push(root.right);
           }
           if(root.left!=null){
               st.push(root.left);
           }
         
       }
       return li;
    }
}
```
