+++
title = "LeetCode - Split Array Largest Sum"
date = 2026-12-02T20:29:16+03:00
tags = ["LeetCode", "Split Array Largest Sum", "Binary_Search", "Hard", "Swift"]
draft = false
+++

### The problem

Given an integer array `nums` and an integer `k`, split `nums` into `k` non-empty subarrays such that the largest sum of any subarray is **minimized**.

Return _the minimized largest sum of the split_.

A **subarray** is a contiguous part of the array.

**Example 1:**

```
Input: nums = [7,2,5,10,8], k = 2
Output: 18
Explanation: There are four ways to split nums into two subarrays.
The best way is to split it into [7,2,5] and [10,8], where the largest sum among the two subarrays is only 18.

```

**Example 2:**

```
Input: nums = [1,2,3,4,5], k = 2
Output: 9
Explanation: There are four ways to split nums into two subarrays.
The best way is to split it into [1,2,3] and [4,5], where the largest sum among the two subarrays is only 9.

```

**Constraints:**

- `1 <= nums.length <= 1000`
- `0 <= nums[i] <= 10^6`
- `1 <= k <= min(50, nums.length)`

#### Explanation


This problem is a tricky one.

The hardest part is to recognize that the split should happen based on the range between (the maximum in `nums` and the total sum of all `nums`).

Usually, when you are asked to split an array, you think about the index that can help you split the array into smaller subarrays. But in this problem, you must think from a different angle and answer these questions: What must be the length of the subarrays so that the number of splits would be less than or equal to `k`?

So, after reframing the problem, it becomes: How can we find the number of splits, and how can we track the length of each subarray without going too far?

To calculate the number of splits, we are going to sum up values from `nums` until the sum is higher than `limit` — by limit, here I mean a number from the range above.

To make scanning through the range faster, we are going to use binary search (because it is guaranteed that the values are going to be in sorted order).

For example, with `nums = [1,0,2,3,5], k = 3`, the limit with `mid = 8` is going to include the entire array as a single split.

![alt image](images/410.png#center)

With `mid = 6`, we are going to have two splits.

![alt image](images/410-1.png#center)

Lastly, with `mid = 5`, we are still going to have two splits, but we cannot go further; therefore, our result is `5`.

![alt image](images/410-2.png#center)

#### Code
```swift
func splitArray(_ nums: [Int], _ k: Int) -> Int {
    var lower = nums.max()!
    var upper = nums.reduce(0, +)
    var res = Int.max

    while lower <= upper {
        let m = (lower + upper) / 2
        var splits = 1
        var sumV = 0
        
        for i in 0 ..< nums.count {
            let newSum = sumV + nums[i]
            
            if newSum > m {
                splits += 1
                sumV = nums[i]
            } else {
                sumV = newSum
            }
        }
        
        if splits > k {
            lower = m + 1
        } else {
            res = min(res, m)
            upper = m - 1
        }
    }
    
    return res
}
```

#### Time/ Space complexity
* Time complexity: O(n*logS)
* Space complexity: O(1)
- where `n` is the number in `nums` and `S = sum(nums) - max(nums) + 1`

#### Thank you for reading! 😊
