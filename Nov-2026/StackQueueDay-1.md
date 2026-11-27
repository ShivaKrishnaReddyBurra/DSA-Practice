# Stack and Queue
---

##### Implement Stack using an array.
```java
class myStack {
    int stack[];
    int top;
    int capacity;
    
    public myStack(int n) {
        stack = new int[n];
        capacity = n;
        top = -1;
    }

    public boolean isEmpty() {
        return top == -1;
    }

    public boolean isFull() {
        return top == capacity -1;
    }

    public void push(int x) {
        if(isFull())
            return;
        stack[++top] = x;
    }

    public void pop() {
        if(isEmpty())
            return;
        top--; 
    }

    public int peek() {
        if(isEmpty())
            return -1;
        return stack[top];
    }
}
```
---

##### Implement Stack using a linked list.
```java
class myStack {
    
    Node top;
    int count;
    
    public myStack() {
        top = null;    
        count = 0;
        
    }

    public boolean isEmpty() {
        return top == null;
    }

    public void push(int x) {
        Node temp = new Node(x);
        temp.next = top;
        top = temp;
        count++;
    }

    public void pop() {
        if(isEmpty())
            return;
            
        Node temp = top;
        top = top.next;
        
        temp = null;
        count--;
        
    }

    public int peek() {
       if(isEmpty())
        return -1;
        
        return top.data;
    }

    public int size() {
        return count;
    }
}
```
---

##### Reverse a string using Stack.
```java
class Solution {
    public String reverse(String S) {
        Stack<Character> s = new Stack<>();
        
        for(char ch : S.toCharArray())
            s.push(ch);
        
        StringBuilder res = new StringBuilder();
        
        while(!s.isEmpty())
            res.append(s.pop());
            
        return res.toString();
    }
}
```
---

##### Check balanced parentheses.
```java
class Solution {
    public boolean isBalanced(String s) {
        Stack<Character> check = new Stack<>();
        
        for(char ch : s.toCharArray())
        {
            if(ch == '[' || ch == '{' || ch == '(')
                check.push(ch);
                
            else if(ch == ']' || ch == '}' || ch == ')')
            {
                if(check.isEmpty())
                    return false;
                
                char top = check.peek();
                
                if((ch == ']' && top != '[') || (ch == '}' && top != '{') || (ch == ')' && top != '('))
                    return false;
                    
                check.pop();
            }
        }
        
        return check.isEmpty();
    }
}
```
---

##### Implement Queue using an array.
```java
class myQueue {
    
    int queue[];
    int capacity;
    int idx;
    
    public myQueue(int n) {
        queue = new int[n];
        capacity = n;
        idx = 0;
    }

    public boolean isEmpty() {
        return idx == 0;
    }

    public boolean isFull() {
        return idx == capacity;
    }

    public void enqueue(int x) {
        if(isFull())
            return;
        
        queue[idx++] = x;
    }

    public void dequeue() {
        if(isEmpty())
            return;
        
        for(int i = 1; i < queue.length; i++)
            queue[i - 1] = queue[i];
        
        idx--;
    }

    public int getFront() {
        if(isEmpty())
            return -1;
            
        return queue[0];
    }

    public int getRear() {
        if(isEmpty())
            return -1;
        
        return queue[idx - 1];
    }
}
```
---
