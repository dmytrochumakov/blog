+++
title = "LeetCode - Permutations II"
date = 2026-12-26T21:33:09+03:00
tags = ["LeetCode", "Permutations II", "Backtracking", "Medium", "Swift"]
draft = false
+++

### The problem

Given a collection of numbers, `nums`, that might contain duplicates, return _all possible unique permutations **in any order**._

**Example 1:**

```
Input: nums = [1,1,2]
Output:
[[1,1,2],
 [1,2,1],
 [2,1,1]]

```

**Example 2:**

```
Input: nums = [1,2,3]
Output: [[1,2,3],[1,3,2],[2,1,3],[2,3,1],[3,1,2],[3,2,1]]

```

**Constraints:**

- `1 <= nums.length <= 8`
- `-10 <= nums[i] <= 10`

#### Explanation

My first thought was to use backtracking to generate every possible combination from the given `nums`. But the problem with usual backtracking is that it produces not only empty subsets but also subsets with different lengths.

The usual backtracking follows these steps:
- First, we need to make a choice (include or exclude an element).
- Then we should go and explore until we reach the base case.
- Then we undo the choice (backtrack).
- Lastly, we repeat these steps until we reach a base case.

![alt image](images/47.png#center)

It looked like this:
```swift
func permuteUnique(_ nums: [Int]) -> [[Int]] {
    var res: [[Int]] = []
    
    func backtrack(_ i: Int, _ arr: inout [Int]) {
        if i == nums.count {
            res.append(arr)
            return
        }
        
        arr.append(nums[i])
        backtrack(i + 1, &arr)
        
        arr.removeLast()
        
        backtrack(i + 1, &arr)
    }
    
    var arr: [Int] = []
    backtrack(0, &arr)
    
    return res
}
```

### Backtracking Solution

#### Explanation
To solve this problem, we must update backtracking in such a way that it can produce unique, non-empty subsets with equal lengths.

To do that, we can reuse the general backtracking idea but with small additions:
- First, we need to produce equal-length subsets. To do so, we need to add an additional for loop inside the backtracking function.
- Second, we must take care of duplicates. We are going to make a `used` array that will store `true` or `false` values and check if the previous value is equal to the current one.

Here is a slightly different example of why the elements must be unique:
![alt image](images/47-1.png#center)

We will need to sort `nums` so that we can group elements and produce the correct output (because, from my observations, if the input is unsorted, it produces duplicate subsets).

This solution takes `O(n! * n)` time because we are creating every possible subset from `nums`.

#### Code
```swift
func permuteUnique(_ nums: [Int]) -> [[Int]] {
    var nums = nums.sorted()
    var res: [[Int]] = []
    var used: [Bool] = Array(repeating: false, count: nums.count)
    
    func backtrack(_ path: inout [Int]) {
        if path.count == nums.count {
            res.append(path)
            return
        }
        
        for i in 0 ..< nums.count {
            if used[i] {
                continue
            }
            
            if i > 0 && nums[i] == nums[i - 1] && !used[i - 1] {
                continue
            }
            
            used[i] = true
            path.append(nums[i])
            
            backtrack(&path)
            
            path.removeLast()
            used[i] = false
        }
    }
    
    var path: [Int] = []
    backtrack(&path)
    
    return res
}
```

#### Time/ Space complexity
* Time complexity: O(n! * n)
* Space complexity: O(n! * n)

#### Thank you for reading! 😊
