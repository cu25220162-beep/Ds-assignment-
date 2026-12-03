# COER UNIVERSITY ROORKEE
**Department of Artificial Intelligence & Machine Learning**  
**Subject:** Data Structure I | **ASSIGNMENT - 1**

---

### Q1. Define Data Structure. Explain its classification with suitable examples and discuss its importance in software development.

* **Definition:** A Data Structure is a specialized format for organizing, processing, retrieving, and storing data efficiently in computer memory.
* **Classification:**
  1. **Primitive Data Structures:** Basic built-in types directly operated upon by machine instructions (e.g., `int`, `float`, `char`, `pointer`).
  2. **Non-Primitive Data Structures:** Derived from primitive types to store collections of data.
     * **Linear Data Structures:** Elements are arranged sequentially (e.g., **Arrays, Linked Lists, Stacks, Queues**).
     * **Non-Linear Data Structures:** Elements are arranged hierarchically or in a network (e.g., **Trees, Graphs**).
* **Importance in Software Development:**
  * **Efficiency:** Choosing the right data structure reduces execution time and memory usage.
  * **Reusability & Abstraction:** Provides clean interfaces (ADTs) so developers can reuse reliable logic.
  * **Scalability:** Helps applications handle large volumes of data smoothly (e.g., database indexing using B-Trees).

---

### Q2. Explain the concept of Algorithm Analysis. Differentiate between Time Complexity and Space Complexity with suitable examples.

* **Algorithm Analysis:** It is the process of determining the computational resources (time and memory) required by an algorithm as a function of input size ($n$) before implementation.
* **Difference between Time Complexity and Space Complexity:**
  * **Time Complexity:**
    * *Definition:* Amount of time taken by an algorithm to run as a function of input size $n$.
    * *Focus:* Counting basic operations and comparisons.
    * *Example:* A single loop running $n$ times has **$O(n)$** time complexity.
  * **Space Complexity:**
    * *Definition:* Total memory space (auxiliary + input space) required by an algorithm during execution.
    * *Focus:* Counting variables, data structures, and function call stacks.
    * *Example:* Creating an auxiliary array of size $n$ takes **$O(n)$** space complexity; swapping two variables takes **$O(1)$** space.

---

### Q3. Define Big O Notation. Determine the Big O complexity of the following code snippets and justify your answer.

* **Big O Notation ($O$):** Big O notation describes the **upper bound (worst-case scenario)** of an algorithm's growth rate. Formally, $f(n) = O(g(n))$ if there exist positive constants $c$ and $n_0$ such that $0 \leq f(n) \leq c \cdot g(n)$ for all $n \geq n_0$.
* **Standard Code Snippets & Justification:**
  1. **Single Loop:** `for(int i=0; i<n; i++)` -> **$O(n)$** (Runs $n$ times linearly).
  2. **Nested Loop:** `for(int i=0; i<n; i++) for(int j=0; j<n; j++)` -> **$O(n^2)$** (Inner loop runs $n$ times for each of the $n$ outer iterations).
  3. **Halving/Doubling Loop:** `for(int i=1; i<n; i*=2)` -> **$O(\log n)$** (Input space doubles/halves by a factor of 2 in each step).

---

### Q4. Differentiate between Best Case, Average Case, and Worst Case complexity. Explain each using the Linear Search algorithm.

Linear Search checks each element of an array of size $n$ sequentially until the target key is found:

1. **Best Case ($\Omega$):** Minimum time taken under optimal conditions.
   * *Linear Search Example:* Target element is at the **first index (`arr[0]`)**. Only 1 comparison is needed -> **$O(1)$**.
2. **Average Case ($\Theta$):** Expected time over all possible inputs of size $n$.
   * *Linear Search Example:* Target element is found around the **middle (`n/2` comparisons)** on average -> **$O(n)$**.
3. **Worst Case ($O$):** Maximum time taken under the most unfavorable conditions.
   * *Linear Search Example:* Target element is at the **last index (`arr[n-1]`)** or **not present** at all. All $n$ elements must be checked -> **$O(n)$**.

---

### Q5. Explain the advantages, limitations, and applications of Arrays. Why are arrays considered a static data structure?

* **Advantages:**
  * Fast random access in **$O(1)$** time using index (`arr[i]`).
  * Better cache locality due to contiguous memory allocation.
* **Limitations:**
  * Fixed size (cannot grow or shrink at runtime).
  * Costly insertion and deletion in the middle ($O(n)$ shifting required).
* **Applications:** Storing matrices/2D grids, lookup tables, implementing other structures like Stacks, Queues, and Heaps.
* **Why Static?** Arrays are called static because their memory size must be specified at compile-time (or fixed upon allocation) and is allocated in a single contiguous block that cannot be dynamically resized during program execution.

---

### Q6. Compare Arrays and Linked Lists based on memory allocation, insertion, deletion, searching, and practical applications.

* **Memory Allocation:**
  * *Array:* Contiguous memory blocks; fixed size (static).
  * *Linked List:* Non-contiguous nodes connected via pointers; dynamic size.
* **Insertion:**
  * *Array:* Costly **$O(n)$** (requires shifting elements).
  * *Linked List:* Efficient **$O(1)$** at head/known node (only pointer updates).
* **Deletion:**
  * *Array:* Costly **$O(n)$** (requires shifting elements).
  * *Linked List:* Efficient **$O(1)$** at head/known node.
* **Searching:**
  * *Array:* **$O(1)$** by index; **$O(n)$** linear; **$O(\log n)$** binary (if sorted).
  * *Linked List:* **$O(n)$** (must traverse sequentially from head).
* **Practical Applications:**
  * *Array:* Mathematical matrices, image pixel buffers, sorting algorithms.
  * *Linked List:* Music playlists, browser history, dynamic memory management.

---

### Q7. Explain the structure and working of a Singly Linked List. Write an algorithm to insert a node at the beginning and at the end of the list.

* **Structure & Working:** A Singly Linked List consists of nodes where each node contains two parts: **Data** and a **Next pointer** storing the address of the subsequent node. The first node is pointed to by `HEAD`, and the last node points to `NULL`.
* **Algorithm 1: Insert at Beginning (`insertBeg(HEAD, val)`)**
  1. Allocate memory for `newNode`.
  2. Set `newNode->data = val`.
  3. Set `newNode->next = HEAD`.
  4. Update `HEAD = newNode`.
* **Algorithm 2: Insert at End (`insertEnd(HEAD, val)`)**
  1. Allocate `newNode`, set `newNode->data = val` and `newNode->next = NULL`.
  2. If `HEAD == NULL`, set `HEAD = newNode` and Exit.
  3. Initialize `temp = HEAD`.
  4. Repeat `temp = temp->next` while `temp->next != NULL`.
  5. Set `temp->next = newNode`.

---

### Q8. Explain the structure of a Doubly Linked List. Discuss its advantages over a Singly Linked List with suitable examples.

* **Structure:** Each node in a Doubly Linked List (DLL) has three fields: **`prev`** (pointer to the previous node), **`data`**, and **`next`** (pointer to the next node).
* **Advantages over Singly Linked List:**
  1. **Bi-directional Traversal:** Can traverse both forward and backward (e.g., Next/Previous track in a media player).
  2. **Easier Deletion:** Given a pointer to a node, it can be deleted in **$O(1)$** time without needing to traverse from `HEAD` to find its predecessor.
  3. **Insertion Before a Node:** Can easily insert a new node before a given node using the `prev` pointer (e.g., Undo/Redo operations in text editors).

---

### Q9. Design algorithms for the following operations on a Linked List: (i) Insertion (ii) Deletion (iii) Searching (iv) Traversal. Analyze their time complexity.

1. **Traversal:** Start `temp = HEAD`. While `temp != NULL`, process `temp->data` and move `temp = temp->next`. -> **Time Complexity: $O(n)$**
2. **Searching:** Start `temp = HEAD`. While `temp != NULL`, if `temp->data == key` return found; else `temp = temp->next`. -> **Time Complexity: $O(n)$**
3. **Insertion (at specific position `pos`):** Traverse to `pos - 1` node (`temp`). Set `newNode->next = temp->next` and `temp->next = newNode`. -> **Time Complexity: $O(1)$ at start, $O(n)$ at arbitrary position.**
4. **Deletion (of a given `key`):** Traverse to find node `curr` with `curr->data == key` keeping track of `prev`. Set `prev->next = curr->next` and free `curr`. -> **Time Complexity: $O(1)$ at start, $O(n)$ for arbitrary key.**

---

### Q10. Define Stack. Explain its operations (Push, Pop, Peek, isEmpty) and discuss at least four real-world applications of stacks.

* **Definition:** A Stack is a linear data structure that follows the **LIFO (Last-In, First-Out)** principle, where insertion and deletion happen only at one end called the **TOP**.
* **Operations:**
  * `Push(x)`: Adds element `x` to the top of the stack ($O(1)$).
  * `Pop()`: Removes and returns the top element ($O(1)$).
  * `Peek()` / `Top()`: Returns the top element without removing it ($O(1)$).
  * `isEmpty()`: Checks whether `TOP == -1` ($O(1)$).
* **Real-World Applications:**
  1. **Undo/Redo** functionality in text editors and graphic software.
  2. **Function Call Stack** in programming languages to manage recursion and local variables.
  3. **Expression Evaluation & Conversion** (Infix to Postfix/Prefix).
  4. **Backtracking** in maze solving and syntax/parentheses checking in compilers.

---

### Q11. Explain the implementation of Stack using Array and Stack using Linked List. Compare both implementations with suitable examples.

* **Array Implementation:** Uses a fixed-size array `arr[MAX]` and an integer `top = -1`. Pushing increments `top`; popping decrements `top`.
* **Linked List Implementation:** Uses dynamic nodes where `HEAD` acts as `top`. Pushing inserts a node at the beginning; popping deletes from the beginning.
* **Comparison:**
  * **Size:** Array has a fixed size (prone to Stack Overflow); Linked List has a dynamic size (grows until heap memory is full).
