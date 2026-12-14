# Array basics in Python

[Open the practice notebook](Arrays_basics.ipynb) · [Browse all 14 exercises](#practice-questions) · [View a still image](assets/array.png)

![A pointer visits seven array elements from left to right. The running maximum starts at -15, rises to -3, then reaches -1 at index 5.](assets/traversal.gif)

## How traversal works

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

The questions follow the order of the [notebook](Arrays_basics.ipynb). The last column gives a quick way to check each result against the sample inputs.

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

## Cases to revisit

- **Second largest** — Try `[5, 5, 3]`. Initializing both tracked values to `5` prevents `3` from becoming the runner-up. Start the second value at negative infinity and handle arrays with fewer than two distinct values.
- **Sorted and rotated** — For a nonempty array, count how often `arr[i] > arr[(i + 1) % len(arr)]`. At most one drop is allowed, including the wrap from last to first. The notebook's membership test checks whether a whole list occurs as an element.
- **Rotation by k** — For a nonempty array, use `k %= len(arr)` before slicing. With the sample input, the result should be `[10, -3, 0, 8, 0, -5, 10]`.
