+++
title = "LeetCode - Reverse Linked List II"
date = 2026-12-07T19:24:38+03:00
tags = ["LeetCode", "Reverse Linked List II", "Linked_List", "Medium", "Swift"]
draft = false
+++

### The problem

Given the `head` of a singly linked list and two integers `left` and `right` where `left <= right`, reverse the nodes of the list from position `left` to position `right`, and return _the reversed list_.

**Example 1:**

![alt image](images/rev2ex2.jpg#center)

```
Input: head = [1,2,3,4,5], left = 2, right = 4
Output: [1,4,3,2,5]

```

**Example 2:**

```
Input: head = [5], left = 1, right = 1
Output: [5]

```

**Constraints:**

- The number of nodes in the list is `n`.
- `1 <= n <= 500`
- `-500 <= Node.val <= 500`
- `1 <= left <= right <= n`

**Follow up:** Could you do it in one pass?

#### Explanation

The brute-force way to solve this problem is to put nodes in an array and just swap elements in a given range. However, this would be too memory-consuming, O(n).

If we want to solve it with a linked list, it would be a little bit trickier.

The visual representation and understanding of what needs to be done are not hard, but the real difficulties come from the implementation.

![alt image](images/92.png#center)

![alt image](images/92-1.png#center)

![alt image](images/92-2.png#center)

The main task here is to set up three pointers:

`leftPart` is responsible for everything that comes before the reversed part. You must be careful how you track this part because you could track the wrong thing since it is a 1-indexed problem.

Next is the reversed part. Nothing special, just the usual linked list reversal.

Lastly, the right part must be stored after you reach the right value.

### Two-Pass Solution

#### Code
```swift
func reverseBetween(_ head: ListNode?, _ left: Int, _ right: Int) -> ListNode? {
    let dNode = ListNode(-501, head)
    
    var i = 1
    var cur = dNode.next
    var reversedPart: ListNode?
    var leftPart: ListNode? = dNode
    var rightPart: ListNode?
    
    while cur != nil {
        let nextN = cur?.next
        
        if i < left {
            leftPart = leftPart?.next
        }
        
        if i >= left && i <= right {
            cur?.next = reversedPart
            reversedPart = cur
        }
        
        if i == right + 1 {
            rightPart = cur
        }
        
        cur = nextN
        i += 1
    }
    
    if left == 1 {
        dNode.next = reversedPart
    } else {
        leftPart?.next = reversedPart
    }
    
    var tail: ListNode? = dNode
    while tail?.next != nil {
        tail = tail?.next
    }
    
    tail?.next = rightPart

    return dNode.next
}
```

#### Time/ Space complexity
* Time complexity: O(n)
* Space complexity: O(1)


### One-Pass Solution

#### Explanation

To make it in one pass, we need to store the tail that is located at the left node.

![alt image](images/92-3.png#center)

#### Code
```swift
func reverseBetween(_ head: ListNode?, _ left: Int, _ right: Int) -> ListNode? {
    let dNode = ListNode(-501, head)
    
    var i = 1
    var cur = dNode.next
    var reversedPart: ListNode?
    var leftPart: ListNode? = dNode
    var rightPart: ListNode?
    var tail: ListNode?
    
    while cur != nil {
        let nextN = cur?.next
        
        if i < left {
            leftPart = leftPart?.next
        }
        
        if i == left {
            tail = cur
        }
        
        if i >= left && i <= right {
            cur?.next = reversedPart
            reversedPart = cur
        }
        
        if i == right + 1 {
            rightPart = cur
        }
        
        cur = nextN
        i += 1
    }
    
    if left == 1 {
        dNode.next = reversedPart
    } else {
        leftPart?.next = reversedPart
    }
    
    tail?.next = rightPart

    return dNode.next
}
```

#### Time/ Space complexity
* Time complexity: O(n)
* Space complexity: O(1)

#### Thank you for reading! 😊
