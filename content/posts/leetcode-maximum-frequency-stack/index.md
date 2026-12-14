+++
title = "LeetCode - Maximum Frequency Stack"
date = 2026-12-14T17:38:44+03:00
tags = ["LeetCode", "Maximum Frequency Stack", "Stack", "Hard", "Swift"]
draft = false
+++

### The problem

Design a stack-like data structure to push elements to the stack and pop the most frequent element from the stack.

Implement the `FreqStack` class:

- `FreqStack()` constructs an empty frequency stack.
- `void push(int val)` pushes an integer `val` onto the top of the stack.
- `int pop()` removes and returns the most frequent element in the stack.

  - If there is a tie for the most frequent element, the element closest to the stack's top is removed and returned.

**Example 1:**

```
Input
["FreqStack", "push", "push", "push", "push", "push", "push", "pop", "pop", "pop", "pop"]
[[], [5], [7], [5], [7], [4], [5], [], [], [], []]
Output
[null, null, null, null, null, null, null, 5, 7, 5, 4]

Explanation
FreqStack freqStack = new FreqStack();
freqStack.push(5); // The stack is [5]
freqStack.push(7); // The stack is [5,7]
freqStack.push(5); // The stack is [5,7,5]
freqStack.push(7); // The stack is [5,7,5,7]
freqStack.push(4); // The stack is [5,7,5,7,4]
freqStack.push(5); // The stack is [5,7,5,7,4,5]
freqStack.pop();   // return 5, as 5 is the most frequent. The stack becomes [5,7,5,7,4].
freqStack.pop();   // return 7, as 5 and 7 is the most frequent, but 7 is closest to the top. The stack becomes [5,7,5,4].
freqStack.pop();   // return 5, as 5 is the most frequent. The stack becomes [5,7,4].
freqStack.pop();   // return 4, as 4, 5 and 7 is the most frequent, but 4 is closest to the top. The stack becomes [5,7].

```

**Constraints:**

- `0 <= val <= 10^9`
- At most `2 * 10^4` calls will be made to `push` and `pop`.
- It is guaranteed that there will be at least one element in the stack before calling `pop`.

#### Explanation

> A stack is a LIFO data structure that pushes and pops elements in O(1) time.

The brute-force way to solve this problem would be to create a separate hashmap that would track the count of each element and, when we `pop`, find the most frequent element. This solution will take O(n) time on each `pop` because we need to find the most frequent element and, if there are multiple of them, resolve the tie.

The slightly faster solution is to use a max heap. The `pop` operation will take O(log n) time, but we are sacrificing `push` time to O(log n) on each call. We still have to keep track of the elements' counts, their index positions, and values to resolve a tie, but it works and passes on LeetCode.

```swift
class FreqStack {
    
    private var count: [Int: Int]
    private var maxHeap: Heap<Helper>
    private var pushIndex: Int
    
    struct Helper: Comparable {
        let count: Int
        let i: Int
        let val: Int
        static func < (lhs: Helper, rhs: Helper) -> Bool {
            if lhs.count == rhs.count {
                return lhs.i < rhs.i
            }
            return lhs.count < rhs.count
        }
    }
    
    init() {
        self.count = [:]
        self.maxHeap = []
        self.pushIndex = 0
    }
    
    func push(_ val: Int) {
        self.count[val, default: 0] += 1
        self.maxHeap.insert(
            Helper(
                count: self.count[val]!,
                i: self.pushIndex,
                val: val
            )
        )
        self.pushIndex += 1
    }
    
    func pop() -> Int {
        let helper = self.maxHeap.removeMax()
        self.count[helper.val]! -= 1
        return helper.val
    }
    
}
```

### Stack of Stacks Solution

#### Explanation
We can get a constant-time solution by storing elements in a hashmap with an underlying array.

The underlying array keeps the elements in order, which gives us the ability to pop the right element in O(1) time.

The hashmap's keys keep track of the most frequent elements.

The max frequency property allows us not to search for the maximum on each pop, which gives us O(1) hashmap lookups.

![alt image](images/895.png#center)

#### Code
```swift
class FreqStack {
    
    private var count: [Int: Int]
    private var stacks: [Int: [Int]]
    private var maxFreq: Int
    
    init() {
        self.count = [:]
        self.stacks = [:]
        self.maxFreq = 0
    }
    
    func push(_ val: Int) {
        self.count[val, default: 0] += 1
        self.maxFreq = max(self.maxFreq, self.count[val]!)
        self.stacks[self.count[val]!, default: []].append(val)
    }
    
    func pop() -> Int {
        let val = self.stacks[self.maxFreq]!.removeLast()
        self.count[val]! -= 1
        if self.stacks[self.maxFreq]!.isEmpty {
            self.maxFreq -= 1
        }
        return val
    }
    
}
```

#### Time/ Space complexity
* Time complexity: O(1) for both push and pop operations
* Space complexity: O(n)

#### Thank you for reading! 😊
