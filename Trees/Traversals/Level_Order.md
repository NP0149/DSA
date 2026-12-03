# Level Order

[Problem Link](https://leetcode.com/problems/binary-tree-level-order-traversal/description/)

```
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     int val;
 *     TreeNode left;
 *     TreeNode right;
 *     TreeNode() {}
 *     TreeNode(int val) { this.val = val; }
 *     TreeNode(int val, TreeNode left, TreeNode right) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */
class Solution {
    public List<List<Integer>> levelOrder(TreeNode root) {
        List<List<Integer>> ans=new ArrayList<>();
        if(root==null){
            return ans;
        }
        Queue<TreeNode> q=new LinkedList<>();
        q.offer(root);
        while(!q.isEmpty()){
         int size=q.size();
         List<Integer> li=new ArrayList<>();
         for(int i=0;i<size;i++){
            TreeNode node=q.poll();
            li.add(node.val);
            if(node.left!=null){
                q.offer(node.left);
            }
            if(node.right!=null){
                q.offer(node.right);
            }
         }
         ans.add(li);
        }
        return ans;
    }
}
```

# Complexity Analysis

Time:O(n)

Space:O(n)
