
# Count of Next Greater Elements (NGE) for Given Indices

## 📌 Problem Statement

You are given:

1. An array `arr` of size `n`.
2. A list of query indices `indices`.

For each index `idx` in `indices`, you need to count the number of elements **to the right of `arr[idx]`** that are **greater than `arr[idx]`**.

### Example

**Input:**

```
arr = [3, 4, 9, 6, 1]
indices = [0, 2]
```

**Output:**

```
[3, 0]
```

**Explanation:**

* For `idx = 0 (arr[0]=3)`: Right side → `[4, 9, 6, 1]` → Greater = 3 elements (4, 9, 6).
* For `idx = 2 (arr[2]=9)`: Right side → `[6, 1]` → Greater = 0.

---

## 🚀 Approach

1. Iterate over each index `idx` in `indices`.
2. For each index, traverse all elements to its **right** in `arr`.
3. Maintain a counter for elements greater than `arr[idx]`.
4. Store the count in the answer list.

This is a straightforward **brute force solution**, acceptable for moderate constraints.

---

## 🧑‍💻 Code

```cpp
class Solution {
  public:
    vector<int> count_NGE(vector<int> &arr, vector<int> &indices) {
        vector<int> ans;
        int n = arr.size();
        
        for (int idx : indices) {
            int count = 0;
            for (int j = idx + 1; j < n; j++) {
                if (arr[j] > arr[idx]) {
                    count++;
                }
            }
            ans.push_back(count);
        }
        
        return ans;
    }
};
```

---

## 📊 Dry Run

Input:

```
arr = [1, 2, 3, 4]
indices = [0, 1]
```

Steps:

* For index `0` (`arr[0] = 1`): right = `[2, 3, 4]` → greater = 3.
* For index `1` (`arr[1] = 2`): right = `[3, 4]` → greater = 2.

Output:

```
[3, 2]
```

---

## ⏱️ Complexity

* **Time Complexity:** O(m \* n),
  where `m = indices.size()`, `n = arr.size()`.
* **Space Complexity:** O(1) (ignoring output storage).

---

## ⚠️ Notes & Pitfalls

* ❌ Do not hardcode queries for only 2 indices. Always use a loop over `indices`.
* ❌ Watch out for `out of range` access when checking `arr[idx+1]`.
* ✅ For **large inputs (n, m up to 10^5)**, this brute-force approach may be too slow.

  * Advanced solutions involve **Segment Tree / Fenwick Tree (BIT)** or **Monotonic Stack + Sweeping**.

