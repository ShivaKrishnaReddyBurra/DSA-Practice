# Stack and Queue
---

##### Next Greater Element.

```java
class Solution {
    public ArrayList<Integer> nextLargerElement(int[] arr) {
        Stack<Integer> stk = new Stack<Integer>();
        ArrayList<Integer> res = new ArrayList<>();
        
        for(int i = 0; i < arr.length; i++)
            res.add(-1);
            
        for(int i = arr.length - 1; i >= 0; i--)
        {
            //removing numbers less than the curr number
            while(!stk.isEmpty() && stk.peek() <= arr[i])
                stk.pop();
            
            //setting the current peek for the curr number 
            if(!stk.isEmpty())
                res.set(i, stk.peek());
                
            stk.push(arr[i]);
        }
        
        return res;
    }
}
```
---

##### Next Smaller Element.
```java
class Solution {
    static ArrayList<Integer> nextSmallerEle(int[] arr) {
        
        Stack<Integer> stk = new Stack<>();
        ArrayList<Integer> res = new ArrayList<>();
        
        for(int i = 0; i < arr.length; i++)
            res.add(-1);
        
        for(int i = arr.length - 1; i >= 0; i--)
        {
            while(!stk.isEmpty() && stk.peek() >= arr[i])
                stk.pop();
            
            if(!stk.isEmpty())
                res.set(i, stk.peek());
                
            stk.push(arr[i]);
        }
        
        return res;
    }
}
```
---

##### Stock Span Problem.
```java
class Solution {
    public ArrayList<Integer> calculateSpan(int[] arr) {
        Stack<Integer> stk = new Stack<>();
        ArrayList<Integer> res = new ArrayList<>(Collections.nCopies(arr.length, 0));
        
        for(int i = 0; i < arr.length; i++)
        {
            //removing ele from stack if curr is greater than stack top
            while(!stk.isEmpty() && arr[stk.peek()] <= arr[i])
                stk.pop();
            
            // If stack is empty, all elements to the left are smaller
            // Else, top of the stack is the last greater element's index    
            if(stk.isEmpty())
                res.set(i, (i + 1));
            else
                res.set(i, (i - stk.peek()));
                
            stk.push(i);
        }
        
        return res;
    }
}
```
---
