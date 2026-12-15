# Arrays and matrices in Python

Practice 25 exercises across two Python notebooks. Open either notebook in Jupyter or VS Code and run the cells in order. Some exercises reuse variables from earlier cells.

| Notebook | Topics | Exercises |
|---|---|---|
| [Basics](Arrays_basics.ipynb) | Traversal, rotation, searching and counting | [14 questions](#practice-questions) |
| [Medium](Arrays_Medium.ipynb) | Hash maps, subarrays, greedy algorithms and matrices | [11 questions](#medium-exercises) |

## How traversal works

![A pointer visits seven array elements from left to right. The running maximum starts at -15, rises to -3, then reaches -1 at index 5.](assets/traversal.gif)

[View a still image](assets/array.png)

The numbers in brackets are **indices**. The number inside each box is the **value** at that index. The pointer `i` visits each position once.

```python
arr = [-15, -3, -20, -3, -8, -1, -10]
largest = arr[0]

for i in range(1, len(arr)):
    if arr[i] > largest:
        largest = arr[i]

print(largest)  # -1
```

Why start with `arr[0]`? Every value here is negative. Starting at zero would leave us with an answer that never appeared in the array. This version assumes the array is nonempty.

At index `3`, the second `-3` ties the current maximum. At index `5`, `-1` takes the lead. The final value, `-10`, leaves it unchanged.

**Time** O(n) · **Extra space** O(1)

## Practice questions

These questions follow the [basics notebook](Arrays_basics.ipynb). Use the last column to check your answers against the sample inputs.

| # | Question | Approaches explored | Expected result |
|---|---|---|---|
| 01 | Find the largest element. | Linear scan, sorting, `max()` | `-1` |
| 02 | Find the second-largest distinct element. | Reverse scan after sorting, set, two tracked values | `-8` |
| 03 | Can a rotation of a nondecreasing array produce the given array? | Sorted check, circular comparisons in notes | Yes for `[11, 22]` with zero shifts |
| 04 | Remove duplicates from a sorted array in place. | Set, temporary list, two pointers | 7 distinct values |
| 05 | Rotate the array left by one position. | Temporary array, shifting, slicing | `[-5, 10, 10, -3, 0, 8, 0]` |
| 06 | Rotate the array left by `k` positions. | Slicing | 10 shifts on 7 values equal 3 shifts |
| 07 | Move all zeros to the end while preserving the order of other values. | Extra list, overwrite, two-pointer swaps, comprehension | `[-3, 5, 5, -2, 8]` followed by 7 zeros |
| 08 | Find the first index of a target, or return `-1` if absent. | Linear search, `list.index()` | First `-5` at index `1` |
| 09 | Find the sorted union of two sorted arrays. | Set union, sort and skip duplicates | 10 distinct values |
| 10 | Find the missing number from `0` through `n`. | Membership checks, sum difference, XOR | `5` |
| 11 | Find the longest run of consecutive ones. | Nested loops, running count, sliding window | 5 ones |
| 12 | Find the longest contiguous subarray with sum `k`. | Three nested loops, running sum for each start | Length 8 for `k = 3` |
| 13 | Find the value that appears once when every other value appears twice. | XOR, frequency map, nested loops | `-9` |
| 14 | Count the occurrences of each value. | `count()`, counting adjacent runs in sorted input | `2` occurs 3 times in the sorted sample |

## Medium exercises

The numbers match the [medium notebook](Arrays_Medium.ipynb), which skips 8 and 12.

| # | Question | Approaches explored | Expected result |
|---|---|---|---|
| 01 | Find two indices whose values sum to the target. | Nested loops, sorted pairs with two pointers, dictionary | Indices `[2, 4]` give `2 + 11 = 13` |
| 02 | Sort an array of zeros, ones and twos. | Bubble sort, Dutch national flag algorithm | `[0, 0, 0, 1, 1, 1, 2, 2, 2]` |
| 03 | Find the value that occurs more than half the time. | Counting, frequency map, sorting, Boyer–Moore voting | `2` appears 5 times in 9 positions |
| 04 | Find the maximum sum of a nonempty contiguous subarray. | Running sum, divide and conquer, Kadane’s algorithm, dynamic programming | `[4, -1, 2, 1]` sums to `6` |
| 05 | Count contiguous subarrays with sum `k`. | Nested loops, running sum, prefix sums with a dictionary | 6 subarrays for `k = 3` |
| 06 | Maximize profit by buying once and selling later. | Pairwise comparisons, tracking the lowest price so far | Buy at `1` and sell at `9` for a profit of `8` |
| 07 | Alternate signs while preserving order within each sign. | Separate lists, direct placement, in-place rotation | `[1, -3, 5, -2, 2, -4, 7, -6]` |
| 09 | Find values at least as large as every value to their right. | Suffix maxima, reverse scan | `[17, 5, 5, 2]` |
| 10 | Find the longest sequence of consecutive integers. | Linear search, sorting, hash set | Length 7 from `-1` through `5` |
| 11 | Zero each row and column containing an original zero. | Extra matrix, row and column markers, in-place markers | Rows 0 and 2 and columns 0 and 2 become zero |
| 13 | Traverse a matrix in clockwise spiral order. | Visited matrix, recursion, four boundaries | Visit all 20 values, ending with `[7, 8, 9, 14, 13, 12]` |

## Cases to revisit

- **Second largest** — Try `[5, 5, 3]`. Initializing both tracked values to `5` prevents `3` from becoming the runner-up. Start the second value at negative infinity and handle arrays with fewer than two distinct values.
- **Sorted and rotated** — For a nonempty array, count how often `arr[i] > arr[(i + 1) % len(arr)]`. At most one drop is allowed, including the wrap from last to first. The notebook's membership test checks whether a whole list occurs as an element.
- **Rotation by k** — For a nonempty array, use `k %= len(arr)` before slicing. With the sample input, the result should be `[10, -3, 0, 8, 0, -5, 10]`.
