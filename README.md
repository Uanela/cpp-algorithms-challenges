# C++ Algorithm Challenges

> 8 Beginner · 5 Mid · 3 Advanced

---

## Beginner

### 1. Reverse an array in-place
**Tags:** arrays, two pointers

Given an integer array, reverse it without using extra memory. Use two pointers from both ends swapping toward the center.

**Hint:** Use two pointers — `left = 0`, `right = n - 1`. Swap and move inward while `left < right`. Try `std::swap()`.

---

### 2. Check if a string is a palindrome
**Tags:** strings, two pointers

Return `true` if a string reads the same forward and backward. Ignore case.

**Hint:** Convert to lowercase with `tolower()`, then use the same two-pointer approach as array reversal.

---

### 3. Find the second largest element
**Tags:** arrays, linear scan

Find the second largest unique value in an unsorted array. Handle edge cases like all duplicates.

**Hint:** Track two variables: `max` and `second_max`. Update both in a single pass — when you find a new max, the old max becomes the new second.

---

### 4. Count vowels in a string
**Tags:** strings, loops

Count how many vowels (a, e, i, o, u) appear in a string, case-insensitively.

**Hint:** Use `find()` on a vowel string like `"aeiou"`, or a `switch` statement. Remember to `tolower()` each character before checking.

---

### 5. FizzBuzz variant
**Tags:** loops, conditionals

Print 1–100, but multiples of 3 print `Fizz`, multiples of 5 print `Buzz`, both print `FizzBuzz`. Extend it: multiples of 7 also print `Jazz`.

**Hint:** Check the combined condition (`% 3 == 0 && % 5 == 0`) first, before individual checks — otherwise you'll print `Fizz` instead of `FizzBuzz`.

---

### 6. Sum of digits
**Tags:** math, loops

Given a non-negative integer, return the sum of its digits. E.g., `1234 → 10`.

**Hint:** Use modulo and integer division in a `while` loop: `num % 10` gives the last digit, `num /= 10` removes it.

---

### 7. Linear search
**Tags:** arrays, search

Find the index of a target value in an unsorted array. Return `-1` if not found.

**Hint:** Simple `for` loop comparing each element. Return the index immediately on match — don't wait for the loop to finish.

---

### 8. Remove duplicates from sorted array
**Tags:** arrays, two pointers

Given a sorted array, remove duplicates in-place and return the new length. No extra memory allowed.

**Hint:** Slow pointer `i` marks the last unique position. Fast pointer `j` scans ahead. When `arr[j] != arr[i]`, advance `i` and copy `arr[j]` into it.

---

## Mid-Level

### 9. Binary search
**Tags:** arrays, divide & conquer, O(log n)

Implement binary search on a sorted array. Return the index of the target, or `-1`. Then extend it to find the *first* occurrence of a duplicate target.

**Hint:** Use `mid = low + (high - low) / 2` to avoid integer overflow. For first occurrence, don't stop at a match — keep searching left and record the candidate index.

---

### 10. Merge two sorted arrays
**Tags:** arrays, two pointers, merge sort

Given two sorted arrays A and B, merge them into a single sorted array. This is the core step of merge sort.

**Hint:** Use two index pointers, one per array. Compare `A[i]` vs `B[j]`, push the smaller one, advance that pointer. After one array is exhausted, flush the remaining elements of the other.

---

### 11. Validate balanced parentheses
**Tags:** stack, strings

Given a string of brackets `()[]{}`  return `true` if every opening bracket has a matching close in the correct order.

**Hint:** Push opening brackets onto a `std::stack`. On a closing bracket, check if the stack top matches — if not or if the stack is empty, return `false`. Valid if the stack is empty at the end.

---

### 12. Two sum
**Tags:** hash map, arrays

Return indices of two numbers in an array that add up to a target. Assume exactly one solution exists. O(n) solution expected.

**Hint:** Use `std::unordered_map<int, int>` to store `value → index` as you scan. For each `num`, check if `target - num` is already in the map before inserting.

---

### 13. Bubble sort with optimization
**Tags:** sorting, O(n²)

Implement bubble sort. Then add the early-exit optimization: if no swaps happened in a pass, the array is already sorted. Analyze when this optimization helps most.

**Hint:** Add a `bool swapped = false` flag at the start of each pass. If it stays `false` after a full pass, `break` early. Best case becomes O(n) for already-sorted input.

---

## Advanced

### 14. Linked list cycle detection
**Tags:** linked list, Floyd's algorithm, two pointers

Given a singly linked list, detect if it has a cycle using O(1) extra memory. Then find the exact node where the cycle begins.

**Hint:** Floyd's algorithm: slow pointer moves 1 step, fast moves 2. If they meet, a cycle exists. To find the entry node: reset slow to head, then advance both one step at a time — they meet at the cycle start.

---

### 15. Recursion: N-Queens count
**Tags:** recursion, backtracking, pruning

Count how many ways N queens can be placed on an N×N board without attacking each other. Start with N=4 to test correctness.

**Hint:** Place one queen per row. Track three sets: columns used, diagonals (`row - col`), and anti-diagonals (`row + col`). Recurse to the next row; backtrack by removing from all three sets on return.

---

### 16. Sliding window maximum
**Tags:** deque, sliding window, O(n)

Given an array and window size `k`, return the maximum value for each window position as it slides across the array. O(n) required — brute force O(n·k) doesn't count.

**Hint:** Use a `std::deque` storing indices in decreasing order of their values. Before adding index `i`, pop from the back while `arr[deque.back()] <= arr[i]`. Pop from the front when the front index is outside the current window. `arr[deque.front()]` is always the current window's max.

---

*Good luck — focus on getting the C++ STL idioms right, not just the logic.*
