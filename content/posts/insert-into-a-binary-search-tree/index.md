+++
title = "LeetCode - Insert into a Binary Search Tree"
date = 2026-12-17T18:50:33+03:00
tags = ["LeetCode", "Insert into a Binary Search Tree", "Trees", "Medium", "Swift"]
draft = false
+++

### The problem

You are given the `root` node of a binary search tree (BST) and a `value` to insert into the tree. Return _the root node of the BST after the insertion_. It is **guaranteed** that the new value does not exist in the original BST.

**Notice** that there may exist multiple valid ways for the insertion, as long as the tree remains a BST after insertion. You can return **any of them**.

**Example 1:**

![alt image](images/insertbst.jpg)

```
Input: root = [4,2,7,1,3], val = 5
Output: [4,2,7,1,3,5]
```

**Example 2:**

```
Input: root = [40,20,60,10,30,50,70], val = 25
Output: [40,20,60,10,30,50,70,null,null,25]

```

**Example 3:**

```
Input: root = [4,2,7,1,3,null,null,null,null,null,null], val = 5
Output: [4,2,7,1,3,5]

```

**Constraints:**

- The number of nodes in the tree will be in the range `[0, 104]`.
- `-10^8 <= Node.val <= 10^8`
- All the values `Node.val` are **unique**.
- `-10^8 <= val <= 10^8`
- It's **guaranteed** that `val` does not exist in the original BST.

#### Explanation

In order to solve this problem, we need to know two things:
- What are the rules for inserting a new node into a binary search tree?
- What are our base cases?

*The rules for inserting a new node are simple*:
- If the new value is **smaller** than the current node value, it must go to the **left**.
- If it is **greater**, we must go to the **right**.

Since all elements are unique, we skip the part where the new value could be equal to the node value.

*As for base cases*:
- We must take care of the case when the **root node could be `nil`**.
- For a recursive call, we should only insert when the **left or right child node is `nil`**, with value validation.

```swift
func insertIntoBST(_ root: TreeNode?, _ val: Int) -> TreeNode? {
    if root == nil {
        return TreeNode(val)
    }

    func helper(_ node: TreeNode?) {
        guard let node = node else { return }

        if node.left == nil && val < node.val {
            node.left = TreeNode(val)
            return
        }

        if node.right == nil && val > node.val {
            node.right = TreeNode(val)
            return
        }

        if val > node.val {
            helper(node.right)
        } else {
            helper(node.left)
        }
    }

    helper(root)

    return root
}
```

There is also a way to reduce memory to constant space by using an iterative approach.

#### Time/ Space complexity
* Time complexity: O(h)
* Space complexity: O(h)
* Where `h` is the height of the binary search tree.

### Iteration Solution

#### Code
```swift
func insertIntoBST(_ root: TreeNode?, _ val: Int) -> TreeNode? {
    if root == nil {
        return TreeNode(val)
    }

    var node = root
    while true {
        if val > node?.val ?? 0 {
            if node?.right == nil {
                node?.right = TreeNode(val)
                return root
            }
            node = node?.right
        } else {
            if node?.left == nil {
                node?.left = TreeNode(val)
                return root
            }
            node = node?.left
        }
    }

    return root
}
```

#### Time/ Space complexity
* Time complexity: O(h)
* Space complexity: O(1)
- Where `h` is the height of the binary search tree.

#### Thank you for reading! 😊
