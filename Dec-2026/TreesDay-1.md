# Trees
---

##### Create a Binary Tree and print its nodes.

```java
class Node {
    int data;
    Node left, right;

    public Node(int item) {
        data = item;
        left = right = null;
    }
}

public class BinaryTree {
    Node root;

    // In-order traversal: Left -> Root -> Right
    void printInOrder(Node node) {
        if (node == null) {
            return;
        }

        printInOrder(node.left);
        System.out.print(node.data + " ");
        printInOrder(node.right);
    }

    public static void main(String[] args) {
        BinaryTree tree = new BinaryTree();

        // Create nodes
        tree.root = new Node(1);
        tree.root.left = new Node(2);
        tree.root.right = new Node(3);
        tree.root.left.left = new Node(4);
        tree.root.left.right = new Node(5);

        System.out.print("In-order traversal: ");
        tree.printInOrder(tree.root); // Output: 4 2 5 1 3
    }
}
```
---

##### Preorder Traversal.

```java
class Solution {
    public ArrayList<Integer> preOrder(Node root) {
        ArrayList<Integer> res = new ArrayList<>();
        traverse(root, res);
        
        return res;
        
       
    }
    
    public void traverse(Node root, ArrayList<Integer> res)
    {
        if(root == null)
            return;
            
        res.add(root.data);
        
        traverse(root.left, res);
        traverse(root.right, res);
    }
}
```
---

##### Inorder Traversal.

```java
class Solution {
    public ArrayList<Integer> inOrder(Node root) {
        ArrayList<Integer> res = new ArrayList<>();
        traverse(root, res);

        return res;

    }
    
    public void traverse(Node root, ArrayList<Integer> res)
    {
        if(root == null)
            return;


        traverse(root.left, res);
        res.add(root.data);
        traverse(root.right, res);
    }

}
```
---

##### Postorder Traversal.

```java
class Solution {
    public ArrayList<Integer> postOrder(Node root) {
        ArrayList<Integer> res = new ArrayList<>();
        traverse(root, res);

        return res;

    }
    
    public void traverse(Node root, ArrayList<Integer> res)
    {
        if(root == null)
            return;

        traverse(root.left, res);
        traverse(root.right, res);
        res.add(root.data);
    }

}
```
---

##### Level Order Traversal.

```java
class Solution {
    public ArrayList<Integer> levelOrder(Node root) {
        if(root == null)
            return null;
        
        ArrayList<Integer> res = new ArrayList<>();
        Queue<Node> q = new LinkedList<>();
        
        q.add(root);
        
        while(!q.isEmpty())
        {
            
            int size = q.size();
            
            for(int i = 0; i < size; i++)
            {
                Node curr = q.poll();
                
                res.add(curr.data);
                
                if(curr.left != null)
                    q.add(curr.left);
                
                if(curr.right != null)
                    q.add(curr.right);
            }
        }
        
        return res;
    }
}
```

```java
    static void levelOrderRec(Node root, int level, ArrayList<ArrayList<Integer>> levels)
    {
        if (root == null)
            return;

        // Create storage for this level if needed
        if (levels.size() <= level)
            levels.add(new ArrayList<>());

        // Store the current node at its level
        levels.get(level).add(root.data);

        // Recursively process left and right subtrees
        levelOrderRec(root.left, level + 1, levels);
        levelOrderRec(root.right, level + 1, levels);
    }

    // Function to perform level order traversal
    static ArrayList<Integer> levelOrder(Node root)
    {
        ArrayList<ArrayList<Integer> > levels
            = new ArrayList<>();
        ArrayList<Integer> res = new ArrayList<>();

        levelOrderRec(root, 0, levels);

        // Flatten all levels into a single list
        for (ArrayList<Integer> level : levels) {
            for (int val : level)
                res.add(val);
        }

        return res;
    }
```
---

##### Count total nodes.

```java
class Solution {

    public int countNodes(Node root) {
        if(root == null)
            return 0;
            
        return 1 + countNodes(root.left) + countNodes(root.right);
    }
}
```
---

##### Count leaf nodes.

```java
class Solution {
    int countLeaves(Node root) {
        if(root == null)
            return 0;
        
        if(root.left == null && root.right == null)
            return 1;
        
        return countLeaves(root.left) + countLeaves(root.right);
    }
}
```
```java
class Solution {
    int countLeaves(Node root) {
        if(root == null)
            return 0;
       
       Queue<Node> q = new LinkedList<>();
       
       q.add(root);
       int count = 0;
       
       while(!q.isEmpty())
       {
           Node curr = q.poll();
           
           if(curr.left == null && curr.right == null)
            count++;
           
           if(curr.left != null)
            q.add(curr.left);
            
           if(curr.right != null)
            q.add(curr.right);
       }
       
       return count;
    }
}
```
---
