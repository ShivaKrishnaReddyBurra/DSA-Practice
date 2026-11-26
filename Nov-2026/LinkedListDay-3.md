# Linked List
---

##### Merge two sorted linked lists.
```java
class Solution {
    Node sortedMerge(Node head1, Node head2) {
        Node dummy = new Node(-1);
        Node ptr = dummy;
        
        while(head1 != null && head2 != null)
        {
            if(head1.data <= head2.data)
            {
                ptr.next = head1;
                head1 = head1.next;
            }
            else
            {
                ptr.next = head2;
                head2 = head2.next;
            }
            
            ptr = ptr.next;
        }
        
        if(head1 != null)
            ptr.next = head1;
        else
            ptr.next = head2;
            
        return dummy.next;
    }
}
```

##### Check whether a linked list is a palindrome.
```java
class Solution {
    public boolean isPalindrome(Node head) {
        if(head == null || head.next == null)
            return true;
            
        Node slow = head, fast = head;
        
        //finding the middle
        while(fast.next != null && fast.next.next != null)
        {
            slow = slow.next;
            fast = fast.next.next;
        }
        
        Node first = head;
        Node second = reverse(slow.next); //reversing from middle
        
        while(second != null)
        {
            if(first.data != second.data)
                return false;
                
            first = first.next;
            second = second.next;
        }
        
        return true;
    }
    
    public static Node reverse(Node head)
    {
        Node curr = head, prev = null, next;
        
        while(curr != null)
        {
            next = curr.next;
            curr.next = prev;
            
            prev = curr;
            curr =  next;
        }
        
        return prev;
    }
}
```