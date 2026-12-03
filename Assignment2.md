# COER UNIVERSITY ROORKEE
**Department of Artificial Intelligence & Machine Learning**  
**Subject:** Data Structure I | **ASSIGNMENT - 3**

---

### Q1. Explain the importance of Searching and Sorting Algorithms in Data Structures. Discuss their applications in real-world systems.

* **Importance:**
  * **Faster Data Retrieval:** Searching algorithms locate specific records quickly in massive datasets.
  * **Enabling Efficient Algorithms:** Sorting arranges data in a logical order, which is a prerequisite for fast algorithms like Binary Search ($O(\log n)$) and duplicate detection.
  * **Resource Optimization:** Reduces CPU cycles and latency in data-intensive applications.
* **Real-World Applications:**
  * **Searching:** Database indexing (SQL queries), autocomplete suggestions in search engines, and contact lookup in smartphones.
  * **Sorting:** E-commerce product filtering (sorting by price, rating, or relevance), ranking search engine results, and leaderboards in online games.

---

### Q2. Differentiate between Linear Search and Binary Search based on algorithm, time complexity, space complexity, advantages, limitations, and applications.

* **Algorithm:**
  * *Linear Search:* Sequentially checks each element from start to end until a match is found.
  * *Binary Search:* Repeatedly divides the sorted search interval in half by comparing the target with the middle element.
* **Time Complexity:**
  * *Linear Search:* Best: **$O(1)$**, Average: **$O(n)$**, Worst: **$O(n)$**.
  * *Binary Search:* Best: **$O(1)$**, Average: **$O(\log n)$**, Worst: **$O(\log n)$**.
* **Space Complexity:**
  * *Linear Search:* **$O(1)$** (Iterative).
  * *Binary Search:* **$O(1)$** (Iterative), **$O(\log n)$** (Recursive call stack).
* **Advantages:**
  * *Linear Search:* Works on unsorted arrays and linked lists; simple to implement.
  * *Binary Search:* Extremely fast for large datasets.
* **Limitations:**
  * *Linear Search:* Very slow for large datasets.
  * *Binary Search:* Requires the dataset to be **sorted** and supports only random-access structures (like arrays).
* **Applications:**
  * *Linear Search:* Small unsorted lists, finding elements in a singly linked list.
  * *Binary Search:* Dictionary lookup, database B-Tree searches, debugging (`git bisect`).

---

### Q3. Write the algorithm for Linear Search. Trace the algorithm to search the element `35` in the array `{12, 18, 25, 35, 42, 50, 60}` and analyze its time complexity.

* **Algorithm (`LinearSearch(Arr, n, key)`):**
  1. Start from index `i = 0`.
  2. Repeat steps 3–4 while `i < n`:
  3. If `Arr[i] == key`, return `i` (Element found) and Exit.
  4. Increment `i = i + 1`.
  5. Return `-1` (Element not found).

* **Trace for `key = 35` in `{12, 18, 25, 35, 42, 50, 60}`:**
  * **Pass 1 (`i = 0`):** Compare `Arr[0]` (`12`) with `35` -> Not equal.
  * **Pass 2 (`i = 1`):** Compare `Arr[1]` (`18`) with `35` -> Not equal.
  * **Pass 3 (`i = 2`):** Compare `Arr[2]` (`25`) with `35` -> Not equal.
  * **Pass 4 (`i = 3`):** Compare `Arr[3]` (`35`) with `35` -> **Match found at index 3!** Stop execution.

* **Time Complexity Analysis:**
  * **Best Case:** $\Omega(1)$ (element at index 0).
  * **Average Case:** $\Theta(n)$ (on average $(n+1)/2$ comparisons).
  * **Worst Case:** $O(n)$ (element at the end or absent).

---

### Q4. Explain the Binary Search Algorithm with a suitable flowchart/diagram. Perform Binary Search to locate the element `42` in the sorted array `{10, 18, 24, 31, 42, 55, 68, 75}`.

* **Algorithm & Flow:**
  1. Initialize `low = 0`, `high = n - 1`.
  2. While `low <= high`:
     * Calculate `mid = low + (high - low) / 2`.
     * If `Arr[mid] == key`, return `mid` (Found).
     * Else if `Arr[mid] < key`, set `low = mid + 1` (Search right half).
     * Else set `high = mid - 1` (Search left half).
  3. Return `-1` (Not found).

* **Flow Diagram:**
  `[Start: low=0, high=n-1] -> [Is low <= high?] --No--> [Return -1]`
  `                                  |--Yes--> [mid = (low+high)/2] -> [Arr[mid] == key?] --Yes--> [Return mid]`
  `                                                                          |--No--> [Arr[mid] < key ? low=mid+1 : high=mid-1] -> (Loop Back)`

* **Trace for `key = 42` in `{10, 18, 24, 31, 42, 55, 68, 75}` ($n = 8$, indices `0` to `7`):**
  * **Iteration 1:** `low = 0`, `high = 7` -> `mid = (0 + 7) / 2 = 3`. `Arr[3] = 31`. Since `31 < 42`, update `low = 3 + 1 = 4`.
  * **Iteration 2:** `low = 4`, `high = 7` -> `mid = (4 + 7) / 2 = 5`. `Arr[5] = 55`. Since `55 > 42`, update `high = 5 - 1 = 4`.
  * **Iteration 3:** `low = 4`, `high = 4` -> `mid = (4 + 4) / 2 = 4`. `Arr[4] = 42`. **Match found at index 4!**

---

### Q5. Compare Bubble Sort, Selection Sort, and Insertion Sort based on working principle, number of comparisons, swaps, time complexity, space complexity, and stability.

* **Working Principle:**
  * *Bubble Sort:* Repeatedly compares adjacent elements and swaps them if out of order.
  * *Selection Sort:* Repeatedly finds the minimum element from the unsorted part and places it at the beginning.
  * *Insertion Sort:* Builds the sorted array one item at a time by inserting each element into its proper position.
* **Comparisons:**
  * *Bubble Sort:* $O(n^2)$ in all cases (unless optimized with a flag, then $O(n)$ best case).
  * *Selection Sort:* Always $\frac{n(n-1)}{2}$ -> $O(n^2)$ in all cases.
  * *Insertion Sort:* $O(n)$ in best case; $O(n^2)$ in average/worst cases.
* **Swaps:**
  * *Bubble Sort:* Up to $O(n^2)$ swaps.
  * *Selection Sort:* At most **$n - 1$ swaps** ($O(n)$ — minimum swaps among the three).
  * *Insertion Sort:* Up to $O(n^2)$ shifts/assignments.
* **Time Complexity (Best / Avg / Worst):**
  * *Bubble Sort:* $O(n)$ / $O(n^2)$ / $O(n^2)$
  * *Selection Sort:* $O(n^2)$ / $O(n^2)$ / $O(n^2)$
  * *Insertion Sort:* $O(n)$ / $O(n^2)$ / $O(n^2)$
* **Space Complexity:** **$O(1)$** (In-place) for all three.
* **Stability:**
  * *Bubble Sort:* **Stable**
  * *Selection Sort:* **Unstable**
  * *Insertion Sort:* **Stable**

---

### Q6. Write the algorithm for Bubble Sort. Sort the array `{45, 12, 78, 23, 56, 11}` using Bubble Sort and show every pass.

* **Algorithm (`BubbleSort(Arr, n)`):**
  1. For `i = 0` to `n - 2`:
     * Set `swapped = false`.
     * For `j = 0` to `n - i - 2`:
       * If `Arr[j] > Arr[j + 1]`, swap `Arr[j]` and `Arr[j + 1]`, set `swapped = true`.
     * If `swapped == false`, break.

* **Step-by-Step Trace for `{45, 12, 78, 23, 56, 11}`:**
  * **Pass 1:**
    * `(45, 12)` -> `{12, 45, 78, 23, 56, 11}`
    * `(45, 78)` -> No swap
    * `(78, 23)` -> `{12, 45, 23, 78, 56, 11}`
    * `(78, 56)` -> `{12, 45, 23, 56, 78, 11}`
    * `(78, 11)` -> `{12, 45, 23, 56, 11, 78}` (`78` is fixed)
  * **Pass 2:**
    * `(12, 45)` -> No swap
    * `(45, 23)` -> `{12, 23, 45, 56, 11, 78}`
    * `(45, 56)` -> No swap
    * `(56, 11)` -> `{12, 23, 45, 11, 56, 78}` (`56` is fixed)
  * **Pass 3:**
    * `(12, 23)` -> No swap
    * `(23, 45)` -> No swap
    * `(45, 11)` -> `{12, 23, 11, 45, 56, 78}` (`45` is fixed)
  * **Pass 4:**
    * `(12, 23)` -> No swap
    * `(23, 11)` -> `{12, 11, 23, 45, 56, 78}` (`23` is fixed)
  * **Pass 5:**
    * `(12, 11)` -> `{11, 12, 23, 45, 56, 78}` (`12` is fixed)
  * **Final Sorted Array:** **`{11, 12, 23, 45, 56, 78}`**

---

### Q7. Explain the working of Selection Sort. Sort the array `{29, 14, 50, 18, 43, 7}` and illustrate each iteration.

* **Working Principle:** The array is divided into a sorted part (left) and an unsorted part (right). In each iteration, the smallest element from the unsorted subarray is selected and swapped with the leftmost unsorted element.

* **Step-by-Step Iterations for `{29, 14, 50, 18, 43, 7}`:**
  * **Iteration 1 (`i = 0`):** Minimum in `{29, 14, 50, 18, 43, 7}` is `7`. Swap `29` and `7`.
    * Array: **`{7, 14, 50, 18, 43, 29}`**
  * **Iteration 2 (`i = 1`):** Minimum in `{14, 50, 18, 43, 29}` is `14`. Already at index 1 (no swap).
    * Array: **`{7, 14, 50, 18, 43, 29}`**
  * **Iteration 3 (`i = 2`):** Minimum in `{50, 18, 43, 29}` is `18`. Swap `50` and `18`.
    * Array: **`{7, 14, 18, 50, 43, 29}`**
  * **Iteration 4 (`i = 3`):** Minimum in `{50, 43, 29}` is `29`. Swap `50` and `29`.
    * Array: **`{7, 14, 18, 29, 43, 50}`**
  * **Iteration 5 (`i = 4`):** Minimum in `{43, 50}` is `43`. Already at index 4 (no swap).
    * Array: **`{7, 14, 18, 29, 43, 50}`**
  * **Final Sorted Array:** **`{7, 14, 18, 29, 43, 50}`**

---

### Q8. Explain the Insertion Sort Algorithm. Sort the array `{38, 27, 43, 3, 9, 82, 10}` step-by-step and analyze its performance.

* **Algorithm:**
  1. Start from index `i = 1` to `n - 1`.
  2. Pick `key = Arr[i]` and set `j = i - 1`.
  3. While `j >= 0` and `Arr[j] > key`, shift `Arr[j + 1] = Arr[j]` and decrement `j`.
  4. Place `Arr[j + 1] = key`.

* **Step-by-Step Trace for `{38, 27, 43, 3, 9, 82, 10}`:**
  * **Initial:** `[38] | 27, 43, 3, 9, 82, 10`
  * **Step 1 (`key = 27`):** Insert `27` before `38` -> `[27, 38] | 43, 3, 9, 82, 10`
  * **Step 2 (`key = 43`):** `43 > 38`, stays in place -> `[27, 38, 43] | 3, 9, 82, 10`
  * **Step 3 (`key = 3`):** Shift `43, 38, 27` right, insert `3` at start -> `[3, 27, 38, 43] | 9, 82, 10`
  * **Step 4 (`key = 9`):** Insert `9` after `3` -> `[3, 9, 27, 38, 43] | 82, 10`
  * **Step 5 (`key = 82`):** `82 > 43`, stays in place -> `[3, 9, 27, 38, 43, 82] | 10`
  * **Step 6 (`key = 10`):** Insert `10` after `9` -> **`[3, 9, 10, 27, 38, 43, 82]`**

* **Performance Analysis:**
  * **Best Case:** $O(n)$ when the array is already sorted.
  * **Worst/Average Case:** $O(n^2)$ when the array is reverse sorted.
  * **Space Complexity:** $O(1)$ (in-place and stable).

---

### Q9. What is Bucket Sort? Explain its algorithm, advantages, limitations, and suitable applications with an example.

