# Heap Data Structure — Complete Notes

**Lessons 1–3 | C++ | DSA & Interview Preparation**

---

# Table of Contents

1. [Introduction to Heap](#1-introduction-to-heap)
2. [Complete Binary Tree](#2-complete-binary-tree)
3. [Types of Heaps](#3-types-of-heaps)
4. [Heap Representation Using Arrays](#4-heap-representation-using-arrays)
5. [Important Heap Formulas](#5-important-heap-formulas)
6. [Insertion in Heap](#6-insertion-in-heap)
7. [Deletion from Heap](#7-deletion-from-heap)
8. [Heapify](#8-heapify)
9. [Building a Heap](#9-building-a-heap)
10. [Priority Queue](#10-priority-queue)
11. [C++ STL Priority Queue](#11-c-stl-priority-queue)
12. [Heap with Pairs and Vectors](#12-heap-with-pairs-and-vectors)
13. [Custom Comparators](#13-custom-comparators)
14. [Heap with Frequency Maps](#14-heap-with-frequency-maps)
15. [Heap with Tree Nodes](#15-heap-with-tree-nodes)
16. [Heap vs BST vs Priority Queue](#16-heap-vs-bst-vs-priority-queue)
17. [Time and Space Complexity](#17-time-and-space-complexity)
18. [Interview Questions and Answers](#18-interview-questions-and-answers)
19. [Quick Revision](#19-quick-revision)

---

# LESSON 1 — HEAP FUNDAMENTALS

## 1. Introduction to Heap

A **Heap** is a specialized tree-based data structure that satisfies two important conditions:

1. It must be a Complete Binary Tree.
2. It must follow the Heap Property.

A heap is mainly used when we need quick access to the minimum or maximum element.

### Applications of Heap

- Priority-based task scheduling.
- Finding Kth largest or smallest elements.
- Finding the median from a data stream.
- Dijkstra's shortest path algorithm.
- Merging K sorted lists.
- Operating system scheduling.
- Event simulation.

## 2. Complete Binary Tree

A Complete Binary Tree is a binary tree in which:

- Every level except possibly the last level is completely filled.
- The last level is filled from left to right without gaps.

### Example of a Complete Binary Tree

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Another valid example:

```text
             10
           /    \
         20      30
        /  \
       40  50
```

### Invalid Complete Binary Tree

```text
             10
           /    \
         20      30
           \    /
           50  60
```

This is not complete because there are gaps before later nodes in the last level.

### Why do heaps use Complete Binary Trees?

- They have minimum possible height for a given number of nodes.
- They can be stored efficiently in an array.
- They allow insertion and deletion in O(log n) time.

## 3. Types of Heaps

There are two primary types of heaps.

### A. Min Heap

In a Min Heap, every parent node must be smaller than or equal to its children.

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Property:

```text
Parent <= Left Child
Parent <= Right Child
```

The root always contains the minimum element.

**Example:** Minimum element = 10.

### B. Max Heap

In a Max Heap, every parent node must be greater than or equal to its children.

```text
             70
           /    \
         50      60
        /  \    /  \
       10  20  30  40
```

Property:

```text
Parent >= Left Child
Parent >= Right Child
```

The root always contains the maximum element.

**Example:** Maximum element = 70.

### Min Heap vs Max Heap

| Property | Min Heap | Max Heap |
|---|---|---|
| Root | Minimum | Maximum |
| Parent-child rule | Parent <= Children | Parent >= Children |
| Priority | Smaller values | Larger values |
| Common use | Kth smallest | Kth largest |

**Important:** A heap is not a completely sorted tree. Only the parent-child relationship is guaranteed.

## 4. Heap Representation Using Arrays

A Complete Binary Tree can be represented using an array without explicitly creating tree nodes.

Consider:

```text
             10
           /    \
         20      30
        /  \    /  \
       40  50  60  70
```

Array representation:

```cpp
int arr[] = {10, 20, 30, 40, 50, 60, 70};
```

Index mapping:

| Index | Value |
|---|---|
| 0 | 10 |
| 1 | 20 |
| 2 | 30 |
| 3 | 40 |
| 4 | 50 |
| 5 | 60 |
| 6 | 70 |

For any node at index `i` in a zero-based array:

```cpp
Parent      = (i - 1) / 2;
Left Child  = 2 * i + 1;
Right Child = 2 * i + 2;
```

Example: For index 1, value = 20.

```text
Parent index = (1 - 1) / 2 = 0
Left index   = 2 * 1 + 1 = 3
Right index  = 2 * 1 + 2 = 4
```

Therefore:

- Parent = 10
- Left child = 40
- Right child = 50

**Important:** An array representing a complete binary tree is not automatically a valid heap. It must also satisfy the heap property.

## 5. Important Heap Formulas

For a zero-based array containing `n` elements:

| Property | Formula |
|---|---|
| Parent index | `(i - 1) / 2` |
| Left child index | `2 * i + 1` |
| Right child index | `2 * i + 2` |
| Last non-leaf index | `n / 2 - 1` |
| First leaf index | `n / 2` |
| Number of leaf nodes | `ceil(n / 2)` |

For a complete binary tree:

- Maximum nodes at level L = `2^L`.
- Maximum nodes with height h = `2^(h+1) - 1`.
- Height = `O(log n)`.

### Why is Heap Height O(log n)?

A complete binary tree has approximately twice as many nodes at each next level.

For height `h`:

```text
n ≈ 2^(h+1) - 1
```

Therefore:

```text
h = O(log n)
```

This is why heap insertion and deletion take O(log n).

---

# LESSON 2 — HEAP OPERATIONS

We will use a Min Heap to understand the operations. For a Max Heap, reverse the comparison conditions.

## 6. Insertion in Heap

Insertion means adding a new element while maintaining:

1. Complete Binary Tree property.
2. Min Heap property.

### Steps

1. Insert the new element at the end of the array.
2. Compare it with its parent.
3. If the new element is smaller than its parent, swap them.
4. Continue until the heap property is satisfied or the element reaches the root.

This process is called **Heapify Up**, **Sift Up**, or **Bubble Up**.

### Example

Initial Min Heap:

```text
             10
           /    \
         20      30
        /  \
       40  50
```

Insert 5.

**Step 1: Add 5 at the end.**

```text
             10
           /    \
         20      30
        /  \    /
       40  50  5
```

**Step 2: Compare 5 with parent 30. Swap.**

```text
             10
           /    \
         20      5
        /  \    /
       40  50  30
```

**Step 3: Compare 5 with parent 10. Swap.**

```text
              5
           /    \
         20      10
        /  \    /
       40  50  30
```

Now the heap property is satisfied.

### Insertion Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Insert element at end]
    B --> C[Find parent index]
    C --> D{Is current element smaller than parent?}
    D -- Yes --> E[Swap current and parent]
    E --> C
    D -- No --> F([Stop])
```

### C++ Code — Min Heap Insertion

```cpp
void insertMinHeap(vector<int>& heap, int value) {

    heap.push_back(value);

    int i = heap.size() - 1;

    while (i > 0) {

        int parent = (i - 1) / 2;

        if (heap[i] < heap[parent]) {

            swap(heap[i], heap[parent]);

            i = parent;
        }
        else {
            break;
        }
    }
}
```

### Complexity

- Insertion at the end: O(1) amortized.
- Heapify up: O(log n).
- Total: O(log n).

## 7. Deletion from Heap

In a standard heap, deletion usually means deleting the root element.

For a Min Heap, the root is the minimum element.

### Steps

1. Store the root element if you need to return it.
2. Replace the root with the last element.
3. Remove the last element.
4. Compare the root with its children.
5. Swap it with the smaller child if necessary.
6. Continue until the heap property is satisfied.

This process is called **Heapify Down**, **Sift Down**, or **Bubble Down**.

### Example

Initial Min Heap:

```text
             10
           /    \
         20      30
        /  \    /
       40  50  60
```

Delete root 10.

**Step 1: Replace root with the last element, 60.**

```text
             60
           /    \
         20      30
        /  \
       40  50
```

**Step 2: Compare 60 with children 20 and 30. Swap with 20.**

```text
             20
           /    \
         60      30
        /  \
       40  50
```

**Step 3: Compare 60 with children 40 and 50. Swap with 40.**

```text
             20
           /    \
         40      30
        /  \
       60  50
```

Now the heap property is satisfied.

### Deletion Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Save root element]
    B --> C[Move last element to root]
    C --> D[Remove last element]
    D --> E[Compare current node with children]
    E --> F{Is a child smaller?}
    F -- Yes --> G[Swap with smaller child]
    G --> E
    F -- No --> H[Return deleted root]
    H --> I([Stop])
```

### C++ Code — Min Heap Deletion

```cpp
int deleteMinHeap(vector<int>& heap) {

    if (heap.empty()) {
        return -1;
    }

    int minimum = heap[0];

    heap[0] = heap.back();

    heap.pop_back();

    int n = heap.size();

    int i = 0;

    while (true) {

        int left = 2 * i + 1;
        int right = 2 * i + 2;

        int smallest = i;

        if (left < n && heap[left] < heap[smallest]) {
            smallest = left;
        }

        if (right < n && heap[right] < heap[smallest]) {
            smallest = right;
        }

        if (smallest == i) {
            break;
        }

        swap(heap[i], heap[smallest]);

        i = smallest;
    }

    return minimum;
}
```

### Complexity

- Replacing root and removing last element: O(1).
- Heapify down: O(log n).
- Total: O(log n).

## 8. Heapify

Heapify means restoring the heap property when a node may violate it.

There are two important forms:

### A. Heapify Up

Used after insertion.

- Compare with parent.
- Swap if the current node has higher priority.
- Move upward.

### B. Heapify Down

Used after deleting the root or during heap construction.

- Compare with children.
- Select the child with higher priority.
- Swap if required.
- Move downward.

For a Min Heap:

- Heapify up swaps when the child is smaller than its parent.
- Heapify down swaps with the smaller child.

For a Max Heap, reverse the comparisons.

### C++ Code — Min Heapify Down

```cpp
void heapify(vector<int>& arr, int n, int i) {

    int smallest = i;

    int left = 2 * i + 1;
    int right = 2 * i + 2;

    if (left < n && arr[left] < arr[smallest]) {
        smallest = left;
    }

    if (right < n && arr[right] < arr[smallest]) {
        smallest = right;
    }

    if (smallest != i) {

        swap(arr[i], arr[smallest]);

        heapify(arr, n, smallest);
    }
}
```

The function checks the current node and its children. If a smaller child exists, it swaps and continues recursively.

Complexity: O(log n), because the function can move down at most the height of the tree.

## 9. Building a Heap

Suppose we have:

```cpp
vector<int> arr = {40, 10, 30, 50, 20};
```

We want to convert it into a valid Min Heap.

There are two approaches.

### Approach 1: Repeated Insertion

Insert every element individually.

Each insertion takes O(log n).

For n elements:

```text
O(n log n)
```

### Approach 2: Bottom-Up Heap Construction

This is more efficient.

Steps:

1. Identify the last non-leaf node.
2. Start heapifying from that node.
3. Move backward toward the root.
4. Apply heapify down at each node.

Last non-leaf index:

```cpp
n / 2 - 1
```

Why do we start there?

All nodes after this index are leaf nodes. A leaf node has no children, so it already satisfies the heap property.

### Build Heap Flowchart

```mermaid
flowchart TD
    A([Start]) --> B[Find last non-leaf index: n/2 - 1]
    B --> C[Set i to last non-leaf index]
    C --> D[Apply heapify at index i]
    D --> E[Decrease i by 1]
    E --> F{Is i >= 0?}
    F -- Yes --> D
    F -- No --> G([Heap built])
```

### C++ Code — Build Min Heap

```cpp
void buildMinHeap(vector<int>& arr) {

    int n = arr.size();

    for (int i = n / 2 - 1; i >= 0; i--) {

        heapify(arr, n, i);
    }
}
```

### Example

Input:

```text
[40, 10, 30, 50, 20]
```

Tree:

```text
             40
           /    \
         10      30
        /  \
       50  20
```

Last non-leaf index:

```text
n = 5

n / 2 - 1 = 5 / 2 - 1 = 1
```

Heapify index 1.

10 is already smaller than both children.

Heapify index 0.

Compare 40 with 10 and 30. Swap with 10.

```text
             10
           /    \
         40      30
        /  \
       50  20
```

Now compare 40 with 50 and 20. Swap with 20.

```text
             10
           /    \
         20      30
        /  \
       50  40
```

Final Min Heap:

```text
[10, 20, 30, 50, 40]
```

### Time Complexity of Build Heap

This is an important interview question.

A common mistake is saying O(n log n), because there are n nodes and heapify takes O(log n).

But bottom-up heap construction is actually O(n).

**Why?**

Not every node requires O(log n) work.

- Approximately half the nodes are leaves: zero work.
- Approximately one-fourth are one level above leaves: at most one step.
- Approximately one-eighth are two levels above leaves: at most two steps.
- Approximately one-sixteenth are three levels above leaves: at most three steps.

Total work:

```text
T(n) = n/4 * 1
     + n/8 * 2
     + n/16 * 3
     + n/32 * 4
     + ...
```

Taking n common:

```text
T(n) = n * (1/4 + 2/8 + 3/16 + 4/32 + ...)
```

The infinite series converges to a constant.

Therefore:

```text
T(n) = O(n)
```

**Final comparison:**

| Method | Time Complexity |
|---|---|
| Repeated insertion | O(n log n) |
| Bottom-up build heap | O(n) |

Bottom-up heap construction is more efficient.

---

# LESSON 3 — PRIORITY QUEUE

## 10. Priority Queue

A Priority Queue is an abstract data type in which elements are removed according to priority rather than insertion order.

A heap is commonly used to implement a Priority Queue.

Example: Insert:

```text
10, 30, 20, 5
```

In a Min Priority Queue, removal order is:

```text
5, 10, 20, 30
```

In a Max Priority Queue, removal order is:

```text
30, 20, 10, 5
```

### Priority Queue vs Normal Queue

| Property | Normal Queue | Priority Queue |
|---|---|---|
| Removal | FIFO | Priority-based |
| First removed | First inserted | Highest-priority element |
| Implementation | Queue | Often Heap |
| Common use | BFS | Scheduling, Dijkstra |

## 11. C++ STL Priority Queue

C++ provides `priority_queue` in the Standard Template Library.

Header:

```cpp
#include <queue>
```

### A. Max Heap

By default, C++ priority_queue creates a Max Heap.

```cpp
priority_queue<int> pq;
```

Example:

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main() {

    priority_queue<int> pq;

    pq.push(10);
    pq.push(30);
    pq.push(20);
    pq.push(5);

    cout << pq.top() << endl;

    pq.pop();

    cout << pq.top() << endl;

    return 0;
}
```

Output:

```text
30
20
```

### B. Min Heap

Use `greater<int>` to create a Min Heap.

```cpp
priority_queue<int, vector<int>, greater<int>> pq;
```

Example:

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

int main() {

    priority_queue<int, vector<int>, greater<int>> pq;

    pq.push(10);
    pq.push(30);
    pq.push(20);
    pq.push(5);

    cout << pq.top() << endl;

    pq.pop();

    cout << pq.top() << endl;

    return 0;
}
```

Output:

```text
5
10
```

## 12. Important Priority Queue Functions

| Function | Purpose | Complexity |
|---|---|---|
| `push(x)` | Insert element | O(log n) |
| `top()` | Access highest-priority element | O(1) |
| `pop()` | Remove highest-priority element | O(log n) |
| `empty()` | Check whether empty | O(1) |
| `size()` | Return number of elements | O(1) |

**Important:** `pop()` does not return the removed element. Call `top()` before `pop()` if you need its value.

Example:

```cpp
int x = pq.top();
pq.pop();
```

### Complete Priority Queue Example

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

int main() {

    priority_queue<int, vector<int>, greater<int>> pq;

    pq.push(40);
    pq.push(10);
    pq.push(30);
    pq.push(20);

    while (!pq.empty()) {

        cout << pq.top() << " ";

        pq.pop();
    }

    return 0;
}
```

Output:

```text
10 20 30 40
```

## 13. Building a Priority Queue Directly from an Array

Instead of inserting elements one by one, we can construct a priority queue from a collection.

Example:

```cpp
vector<int> arr = {40, 10, 30, 50, 20};

priority_queue<int, vector<int>, greater<int>> pq(
    greater<int>(), arr
);
```

This creates a Min Priority Queue from the vector.

The heap construction takes O(n) time.

For comparison:

```cpp
priority_queue<int, vector<int>, greater<int>> pq;

for (int x : arr) {
    pq.push(x);
}
```

Repeated insertion takes O(n log n).

---

# ADVANCED HEAP STORAGE

## 14. Heap with Pairs

A heap does not need to store only integers.

It can store:

- Pairs.
- Vectors.
- Custom structures.
- Tree node pointers.
- Frequency and element combinations.

### Default Pair Ordering

C++ pairs are compared lexicographically.

This means:

1. Compare the first element.
2. If first elements are equal, compare the second element.

Example:

```cpp
priority_queue<pair<int, int>> pq;

pq.push({2, 50});
pq.push({5, 10});
pq.push({5, 20});
pq.push({3, 40});
```

The top element is:

```text
{5, 20}
```

Because it has the largest first element, and among pairs with first element 5, the second element 20 is larger.

### Min Heap of Pairs

```cpp
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pq;
```

This creates a Min Heap using lexicographical pair ordering.

Example:

```cpp
#include <iostream>
#include <queue>
#include <vector>
using namespace std;

int main() {

    priority_queue<
        pair<int, int>,
        vector<pair<int, int>>,
        greater<pair<int, int>>
    > pq;

    pq.push({3, 40});
    pq.push({1, 20});
    pq.push({1, 10});
    pq.push({2, 30});

    while (!pq.empty()) {

        cout << pq.top().first << " "
             << pq.top().second << endl;

        pq.pop();
    }

    return 0;
}
```

Output:

```text
1 10
1 20
2 30
3 40
```

## 15. Custom Comparators

Sometimes the default ordering is not what we want.

A custom comparator defines which element should have higher priority.

Example requirement:

- First element should be in descending order.
- If first elements are equal, second element should be in ascending order.

### C++ Code

```cpp
struct Compare {

    bool operator()(pair<int, int> a, pair<int, int> b) {

        if (a.first == b.first) {
            return a.second > b.second;
        }

        return a.first < b.first;
    }
};

int main() {

    priority_queue<
        pair<int, int>,
        vector<pair<int, int>>,
        Compare
    > pq;

    pq.push({5, 20});
    pq.push({5, 10});
    pq.push({3, 30});
    pq.push({7, 40});

    while (!pq.empty()) {

        cout << pq.top().first << " "
             << pq.top().second << endl;

        pq.pop();
    }
}
```

Output:

```text
7 40
5 10
5 20
3 30
```

### Understanding the Comparator

```cpp
return a.first < b.first;
```

This gives higher priority to the larger first value.

```cpp
return a.second > b.second;
```

When first values are equal, this gives higher priority to the smaller second value.

**Remember:** For `priority_queue`, the comparator returns true when the first argument should come after the second argument in priority order.

## 16. Heap with Vectors

A priority queue can store vectors too.

Example:

```cpp
priority_queue<
    vector<int>,
    vector<vector<int>>,
    greater<vector<int>>
> pq;
```

Vectors are also compared lexicographically.

Example:

```cpp
pq.push({5, 2, 3});
pq.push({1, 8, 4});
pq.push({3, 2, 1});
```

The top vector is:

```text
{1, 8, 4}
```

This is useful in problems where we store:

```text
{distance, x, y}
```

For example, finding K closest points or processing grid coordinates.

## 17. Heap with Frequency Maps

A common interview pattern combines an `unordered_map` and a heap.

Suppose:

```cpp
vector<int> arr = {1, 1, 1, 2, 2, 3};
```

First, count frequencies.

```cpp
unordered_map<int, int> freq;

for (int x : arr) {
    freq[x]++;
}
```

Frequency map:

```text
1 -> 3
2 -> 2
3 -> 1
```

Now store `{frequency, element}` in a Max Heap.

```cpp
priority_queue<pair<int, int>> pq;

for (auto it : freq) {

    pq.push({it.second, it.first});
}
```

The heap prioritizes the largest frequency.

This approach is useful for:

- LeetCode 347: Top K Frequent Elements.
- LeetCode 692: Top K Frequent Words, with an appropriate custom comparator.

## 18. Heap with Tree Nodes

A heap can also store pointers to tree nodes.

For example, in Merge K Sorted Lists, we may store linked-list node pointers in a Min Heap.

We need a comparator that compares node values.

```cpp
struct Compare {

    bool operator()(ListNode* a, ListNode* b) {

        return a->val > b->val;
    }
};

priority_queue<
    ListNode*,
    vector<ListNode*>,
    Compare
> pq;
```

The node with the smallest value gets the highest priority.

This is an important example of using a heap with custom objects.

---

# 16. Heap vs BST vs Priority Queue

| Feature | Heap | Binary Search Tree | Priority Queue |
|---|---|---|---|
| Structure | Complete binary tree | Search tree | Abstract data type |
| Main purpose | Min/Max access | Searching | Priority-based removal |
| Root | Min or Max | Depends on values | Highest-priority item |
| Search arbitrary element | O(n) | O(log n) average if balanced | O(n) |
| Insert | O(log n) | O(log n) average if balanced | O(log n) with heap implementation |
| Delete root/min/max | O(log n) | O(log n) if balanced and operation is known | O(log n) |

Important distinction:

- Heap is a data structure.
- Priority Queue is an abstract data type.
- A heap is a common way to implement a Priority Queue.

---

# 17. Time and Space Complexity

## Time Complexity Summary

| Operation | Time Complexity |
|---|---|
| Access root | O(1) |
| Insert element | O(log n) |
| Delete root | O(log n) |
| Heapify down | O(log n) |
| Heapify up | O(log n) |
| Build heap — bottom-up | O(n) |
| Build heap — repeated insertion | O(n log n) |
| Search arbitrary element | O(n) |
| Get size | O(1) |
| Check empty | O(1) |

## Space Complexity

- Array-based heap storage: O(n).
- Auxiliary space for iterative heapify: O(1).
- Recursive heapify stack: O(log n).
- Priority Queue storing n elements: O(n).

---

# 18. Interview Questions and Answers

## Basic Questions

### Q1. What is a Heap?

A Heap is a complete binary tree that satisfies the heap property. In a Min Heap, the parent is smaller than or equal to its children. In a Max Heap, the parent is greater than or equal to its children.

### Q2. What are the types of heaps?

There are two main types:

1. Min Heap — smallest element at the root.
2. Max Heap — largest element at the root.

### Q3. Why is a heap a complete binary tree?

A complete binary tree keeps its height minimum for a given number of nodes. This allows efficient array representation and guarantees O(log n) height.

### Q4. Is a heap a sorted data structure?

No. A heap only maintains the parent-child ordering property. Sibling nodes and nodes at different subtrees are not necessarily sorted.

### Q5. Why is the root important in a heap?

The root always contains the minimum element in a Min Heap or maximum element in a Max Heap. Therefore, accessing the root takes O(1).

### Q6. Can a heap contain duplicate elements?

Yes. Duplicate values are allowed as long as the heap property is maintained.

### Q7. Can we search for an arbitrary element efficiently in a heap?

No. Searching can take O(n), because the heap only guarantees parent-child ordering, not complete sorted ordering.

### Q8. Why do we use an array to represent a heap?

A heap is a complete binary tree, so its nodes can be stored level by level in an array without requiring pointers between nodes. Parent and child positions can be calculated using indices.

## Heap Operation Questions

### Q9. What happens during heap insertion?

The new element is added at the end to preserve the complete binary tree property. Then it is compared with its parent and moved upward until the heap property is restored.

### Q10. What is heapify?

Heapify is the process of restoring the heap property when a node violates it. It can move a node upward or downward depending on the operation.

### Q11. Why do we delete the root instead of any arbitrary element?

The root contains the highest-priority element. Standard heap operations efficiently support removing this element. Arbitrary deletion requires locating the element first, which can take O(n).

### Q12. Why do we replace the root with the last element during deletion?

The last element is at the deepest, rightmost position. Moving it to the root and removing its old position preserves the complete binary tree structure. Heapify down then restores the heap property.

### Q13. What is the difference between heapify up and heapify down?

Heapify up moves an element toward the root, usually after insertion. Heapify down moves an element toward the leaves, usually after root deletion or during build heap.

### Q14. What is the time complexity of insertion and deletion?

Both take O(log n), because an element can move at most through the height of the complete binary tree.

## Build Heap Questions

### Q15. What is the time complexity of building a heap?

Bottom-up build heap takes O(n), while inserting n elements one at a time takes O(n log n).

### Q16. Why does bottom-up build heap start from n/2 - 1?

All nodes from index n/2 onward are leaves. Leaves have no children and automatically satisfy the heap property. Therefore, we begin with the last non-leaf node.

### Q17. Why is build heap O(n), not O(n log n)?

Most nodes are near the bottom and require very little heapify work. Half the nodes are leaves and require no work, while progressively fewer nodes exist at greater heights. The sum of all heapify work is O(n).

### Q18. What is the height of a heap?

The height is O(log n), because a heap is a complete binary tree.

## Priority Queue Questions

### Q19. What is a Priority Queue?

A Priority Queue is an abstract data type in which elements are removed based on priority rather than insertion order. A heap is commonly used to implement it.

### Q20. What is the default behavior of C++ priority_queue?

C++ `priority_queue` is a Max Heap by default. The largest element is available at `top()`.

### Q21. How do you create a Min Heap in C++?

```cpp
priority_queue<int, vector<int>, greater<int>> pq;
```

### Q22. What is the difference between top() and pop()?

`top()` returns a reference to the highest-priority element without removing it. `pop()` removes that element and returns nothing.

### Q23. Can we directly access the second-largest element in a priority_queue?

No. A priority_queue exposes only the top element. To access the next element, we need to remove the current top, or work on a copy.

### Q24. Can a Priority Queue store pairs?

Yes. We can use `pair<int,int>` and define the required ordering using default pair comparison or a custom comparator.

### Q25. What is a custom comparator?

A custom comparator defines the priority order of elements when the default ordering is insufficient.

### Q26. Can a heap store objects or pointers?

Yes. A heap can store any type for which an appropriate ordering is defined. For custom objects and pointers, a comparator can compare the required fields.

## Interview-Level Questions

### Q27. When should we think about using a heap?

Think about a heap when a problem repeatedly asks for:

- Minimum or maximum element.
- Kth largest or Kth smallest element.
- Top K frequent elements.
- K closest elements.
- Dynamic median.
- Efficient scheduling or priority selection.
- Merging multiple sorted collections.

### Q28. How do you find the Kth largest element efficiently?

Maintain a Min Heap of size K. Insert each element, and if the heap size exceeds K, remove the smallest. The root will be the Kth largest element.

Time complexity: O(n log k).

### Q29. How do you find the Kth smallest element efficiently?

Maintain a Max Heap of size K. Insert each element, and if the heap size exceeds K, remove the largest. The root will be the Kth smallest element.

Time complexity: O(n log k).

### Q30. Why use a Min Heap for Kth largest?

We want to retain the K largest elements. The smallest among these K elements should be removed whenever a larger candidate enters the heap. A Min Heap gives us this smallest retained element in O(1).

### Q31. Why use a Max Heap for Kth smallest?

We want to retain the K smallest elements. The largest among these K elements should be removed whenever a smaller candidate enters the heap. A Max Heap gives us this largest retained element in O(1).

### Q32. Can we use a heap to implement Dijkstra's algorithm?

Yes. A Min Priority Queue can efficiently select the vertex with the smallest current tentative distance.

### Q33. What is lazy deletion in heap problems?

Lazy deletion means we do not immediately remove outdated elements from a heap. Instead, we identify and discard them when they reach the top. This is useful in problems involving sliding windows or changing priorities.

### Q34. What is the difference between a heap and a sorted array?

A sorted array keeps all elements in sorted order, while a heap only maintains the parent-child priority relationship. A heap provides O(1) root access and O(log n) insertion and root deletion without maintaining a fully sorted collection.

---

# 19. Quick Revision

| Question | Answer |
|---|---|
| Min Heap root | Minimum |
| Max Heap root | Maximum |
| Heap structure | Complete Binary Tree |
| Parent index | `(i-1)/2` |
| Left child | `2*i+1` |
| Right child | `2*i+2` |
| Last non-leaf | `n/2-1` |
| Height | O(log n) |
| Insert | O(log n) |
| Delete root | O(log n) |
| Peek root | O(1) |
| Bottom-up build | O(n) |
| Repeated insertion build | O(n log n) |
| Arbitrary search | O(n) |
| C++ default priority_queue | Max Heap |
| C++ Min Heap | `greater<int>` |
| Kth largest | Min Heap of size K |
| Kth smallest | Max Heap of size K |

## C++ Syntax Cheat Sheet

```cpp
#include <bits/stdc++.h>
using namespace std;

// MAX HEAP
priority_queue<int> maxHeap;

// MIN HEAP
priority_queue<int, vector<int>, greater<int>> minHeap;

// INSERT
maxHeap.push(10);
minHeap.push(10);

// ACCESS TOP
maxHeap.top();
minHeap.top();

// DELETE TOP
maxHeap.pop();
minHeap.pop();

// SIZE
maxHeap.size();

// EMPTY
maxHeap.empty();

// MIN HEAP OF PAIRS
priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    greater<pair<int, int>>
> pairMinHeap;

// MAX HEAP OF PAIRS
priority_queue<pair<int, int>> pairMaxHeap;

// CUSTOM COMPARATOR
struct Compare {
    bool operator()(pair<int, int> a, pair<int, int> b) {
        return a.first > b.first;
    }
};

priority_queue<
    pair<int, int>,
    vector<pair<int, int>>,
    Compare
> customHeap;
```

## What You Must Remember

1. Heap = Complete Binary Tree + Heap Property.
2. Min Heap gives the minimum element at the root.
3. Max Heap gives the maximum element at the root.
4. Heap is not a completely sorted structure.
5. Insertion uses heapify up.
6. Root deletion uses heapify down.
7. Bottom-up build heap takes O(n).
8. C++ priority_queue is a Max Heap by default.
9. `greater<int>` creates a Min Heap.
10. Custom comparators allow heaps to store pairs, vectors, objects and pointers.

---

## Practice Plan — Lessons 4–8

After completing heap theory, practise these patterns through LeetCode:

1. Top K Elements.
2. Two Heaps.
3. K-way Merge.
4. Greedy + Heap / Scheduling.
5. Advanced Heap Applications.

The goal is to recognize the correct heap pattern, choose Min Heap or Max Heap, implement it, and analyze its complexity.

**Theory status:** Lessons 1–3 completed.  
**Next stage:** Lessons 4–8 — Direct LeetCode problem solving.
