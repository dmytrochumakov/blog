+++
title = "LeetCode - Extra Characters in a String"
date = 2026-12-23T18:35:20+03:00
tags = ["LeetCode", "Extra Characters in a String", "Tries", "Medium", "Swift"]
draft = false
+++

### The problem

You are given a **0-indexed** string `s` and a dictionary of words `dictionary`. You have to break `s` into one or more **non-overlapping** substrings such that each substring is present in `dictionary`. There may be some **extra characters** in `s` which are not present in any of the substrings.

Return _the **minimum** number of extra characters left over if you break up_ `s` _optimally._

**Example 1:**

```
Input: s = "leetscode", dictionary = ["leet","code","leetcode"]
Output: 1
Explanation: We can break s in two substrings: "leet" from index 0 to 3 and "code" from index 5 to 8. There is only 1 unused character (at index 4), so we return 1.

```

**Example 2:**

```
Input: s = "sayhelloworld", dictionary = ["hello","world"]
Output: 3
Explanation: We can break s in two substrings: "hello" from index 3 to 7 and "world" from index 8 to 12. The characters at indices 0, 1, 2 are not used in any substring and thus are considered as extra characters. Hence, we return 3.

```

**Constraints:**

- `1 <= s.length <= 50`
- `1 <= dictionary.length <= 50`
- `1 <= dictionary[i].length <= 50`
- `dictionary[i]` and `s` consists of only lowercase English letters
- `dictionary` contains distinct words

#### Explanation

In order to solve this problem, we are going to recursively generate substrings.

A recursive solution helps us find all possible substrings, not just substrings that we can create from 0 to n.

To avoid generating the same substring multiple times, we are going to use a hashmap.
The `words` hashset helps us with constant lookups.

This solution will take O(n^3) time and O(n) space.

``` swift 
func minExtraChar(_ s: String, _ dictionary: [String]) -> Int {
    let sArr = Array(s)
    let words = Set(dictionary)
    var cache: [Int: Int] = [:]
    
    func dfs(_ i: Int) -> Int {
        if i == s.count {
            return 0
        }
        
        if let cached = cache[i] {
            return cached
        }
        
        var res = 1 + dfs(i + 1)
        for j in i ..< s.count {
            if words.contains(String(sArr[i ... j])) {
                res = min(res, dfs(j + 1))
            }
        }
        
        cache[i] = res
        
        return res
    }
    
    return dfs(0)
}
```

### Trie Solution

#### Explanation
We can achieve O(n^2) time complexity by replacing substring creation with a Prefix Tree (Trie) data structure. It checks if words start with a given prefix in constant time. The general idea stays the same.

#### Code
```swift
final class TrieNode {
    
    var children: [Character: TrieNode]
    var endOfWord: Bool
    
    init() {
        self.children = [:]
        self.endOfWord = false
    }
    
}
    
final class Trie {
    
    let root: TrieNode
    
    init() {
        self.root = TrieNode()
    }
    
    func addWord(_ word: String) {
        var cur: TrieNode? = self.root
        for c in word {
            if cur?.children[c] == nil {
                cur?.children[c] = TrieNode()
            }
            cur = cur?.children[c]
        }
        cur?.endOfWord = true
    }
    
}

func minExtraChar(_ s: String, _ dictionary: [String]) -> Int {
    let sArr = Array(s)
    var cache: [Int: Int] = [:]
    let trie = Trie()
    
    for word in dictionary {
        trie.addWord(word)
    }
    
    func dfs(_ i: Int) -> Int {
        if i == s.count {
            return 0
        }
        
        if let cached = cache[i] {
            return cached
        }
        
        var res = 1 + dfs(i + 1)
        var cur: TrieNode? = trie.root
        for j in i ..< s.count {
            if cur?.children[sArr[j]] == nil {
                break
            }
            cur = cur?.children[sArr[j]]
            if cur?.endOfWord ?? false {
                res = min(res, dfs(j + 1))
            }
        }
        
        cache[i] = res
        
        return res
    }
    
    return dfs(0)
}
```

#### Time/ Space complexity
* Time complexity: O(n^2)
* Space complexity: O(n)

#### Thank you for reading! 😊
