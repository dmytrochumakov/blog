+++
title = "LeetCode - Reorganize String"
date = 2027-01-01T15:19:57+03:00
tags = ["LeetCode", "Reorganize String", "Heap", "Medium", "Swift"]
draft = false
+++

### The problem

Given a string `s`, rearrange the characters of `s` so that any two adjacent characters are not the same.

Return _any possible rearrangement of_ `s` _or return_ `""` _if not possible_.

**Example 1:**

```
Input: s = "aab"
Output: "aba"

```

**Example 2:**

```
Input: s = "aaab"
Output: ""

```

**Constraints:**

- `1 <= s.length <= 500`
- `s` consists of lowercase English letters.

#### Explanation

Happy New Year! I hope this year brings you plenty of joy and wonderful memories.

There are multiple ways to solve this problem, but I will focus on the Heap.

The solution is straightforward, but the most annoying part is handling edge cases. The one that bites the most is handling cases where two adjacent characters are the same.

In order to solve this problem, we will need to create a frequency hashmap. It will lay the foundation for the Heap.

We are going to use not just a usual Heap but a Max Heap because, in order to build a correct result string, we need to `pop` the maximum value.

If you try to use a MinHeap, you would end up with the same adjacent characters.

![alt image](images/767.png#center)

To handle the edge case with the same adjacent characters, we are going to postpone `pushing` back the popped character with its updated frequency until the next iteration.

![alt image](images/767-1.png#center)

My initial solution looked like this:

```swift
struct Helper: Comparable {
    var freq: Int
    let char: Character
    static func < (lhs: Helper, rhs: Helper) -> Bool {
        return lhs.freq < rhs.freq
    }
}

func reorganizeString(_ s: String) -> String {
    var freq: [Character: Int] = [:]
    for char in s {
        freq[char, default: 0] += 1
    }

    var maxHeap: Heap<Helper> = []
    for char in freq.keys {
        maxHeap.insert(Helper(freq: freq[char]!, char: char))
    }

    var res = ""
    var last: Helper?
    for _ in 0 ..< s.count {
        if maxHeap.isEmpty {
            return ""
        }
        var helper = maxHeap.removeMax()
        if helper.freq == 0 {
            break
        }
        res += String(helper.char)
        if let last = last {
            maxHeap.insert(last)
        }
        helper.freq -= 1
        last = helper
    }

    if res.count != s.count {
        return ""
    } else {
        return res
    }
}
```

The time complexity is O(n*logk), and the space complexity is O(k), where `n` is the length of the input `s` and `k` is the number of distinct characters in `s`. `logk` comes from pushing and popping from the Heap.

This solution looks messy. Let's make it more readable.

### Solution

#### Explanation

We can replace the for loop with a while loop, remove an unnecessary check, and move some logic around.

#### Code

```swift
struct Helper: Comparable {
    var freq: Int
    let char: Character
    static func < (lhs: Helper, rhs: Helper) -> Bool {
        return lhs.freq < rhs.freq
    }
}

func reorganizeString(_ s: String) -> String {
    var freq: [Character: Int] = [:]
    for char in s {
        freq[char, default: 0] += 1
    }

    var maxHeap: Heap<Helper> = []
    for char in freq.keys {
        maxHeap.insert(Helper(freq: freq[char]!, char: char))
    }

    var res = ""
    var prev: Helper?
    while !maxHeap.isEmpty || prev != nil {
        if let prev = prev, maxHeap.isEmpty {
            return ""
        }

        var helper = maxHeap.removeMax()
        res += String(helper.char)
        helper.freq -= 1

        if let prevVal = prev {
            maxHeap.insert(prevVal)
            prev = nil
        }

        if helper.freq != 0 {
            prev = helper
        }
    }

    return res
}
```

#### Time/ Space complexity

* Time complexity: O(n*logk)
* Space complexity: O(k)
- where `n` is the length of the input `s` and `k` is the number of distinct characters in `s`.

#### Thank you for reading! 😊
