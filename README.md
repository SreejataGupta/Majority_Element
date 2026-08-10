# Majority Element (LeetCode / DSA)

A Java implementation for finding the majority element in an array—defined as the element that appears more than `n / 2` times.

## 📌 Problem Statement

Given an integer array `nums` of size `n`, return the majority element of the array. The array is guaranteed to contain a majority element.

- **Input:** `nums = [2, 2, 1, 1, 1, 2, 2]`
- **Output:** `2`

## 🚀 Approach: Boyer-Moore Voting Algorithm

This solution uses **Boyer-Moore’s Voting Algorithm**, which identifies the majority element efficiently by cancelling out non-majority elements.

1. Maintain a candidate element and a `count` initialized to `0`.
2. Iterate through the array:
   - If `count` is `0`, set the current element as the candidate.
   - If the current element matches the candidate, increment `count`.
   - Otherwise, decrement `count`.
3. Since a majority element is guaranteed to exist (frequency > `n / 2`), the remaining candidate at the end of the traversal is the correct answer.

## ⏱️ Complexity Analysis

| Metric | Complexity |
| :--- | :--- |
| **Time Complexity** | $O(N)$ — Single pass through the array |
| **Space Complexity** | $O(1)$ — Uses constant extra space |

## 💻 Java Code

```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;

        for (int num : nums) {
            if (count == 0) {
                candidate = num;
            }
            if (num == candidate) {
                count++;
            } else {
                count--;
            }
        }

        return candidate;
    }
}
