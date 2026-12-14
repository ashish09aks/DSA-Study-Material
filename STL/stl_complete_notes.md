# C++ STL — Complete Student Notes

This guide covers the core concepts of the C++ Standard Template Library (STL), including iterators, internal data structures, container methods, common edge cases, and custom comparators.

---

## 1. Iterators & the `auto` Keyword

### What are Iterators?
Iterators behave like pointers that point to elements inside a container.
* `v.begin()` $\rightarrow$ Points to the **first** element.
* `v.end()` $\rightarrow$ Points to the position **just after the last** element (past-the-end). **Never dereference `*v.end()` (Undefined Behavior).**
* `v.rbegin()` / `v.rend()` $\rightarrow$ Used for reverse traversal.

```cpp
vector<int> v = {10, 20, 30};

// Explicit (older) way
vector<int>::iterator it = v.begin();
cout << *it << "\n"; // 10

// Modern way (Recommended)
auto it2 = v.begin();
```

### Iterator Categories

| Category | Containers | Allowed Operations |
| :--- | :--- | :--- |
| **Random Access** | `vector`, `deque`, `string`, `array` | `it + 5`, `it - 2`, `it1 < it2`, `it[i]`, `it++`, `it--` |
| **Bidirectional** | `set`, `multiset`, `map`, `list` | Only `it++`, `it--`, `it1 == it2`, `it1 != it2` |
| **Forward** | `unordered_set`, `unordered_map`, `forward_list` | Only `it++` |

> **Important Note:** Expressions like `v.begin() + 5` only work on `vector` and `deque` because their memory is **contiguous**. In `set` and `map`, data is stored in non-contiguous tree nodes, so `st.begin() + 5` causes a **Compilation Error**. To move $k$ steps forward on a `set`/`map`, use `next(it, k)` or `advance(it, k)` (note: this takes $O(k)$ time).

### Using `auto` Properly
`auto` automatically deduces the type of a variable at compile time. It is especially useful for long iterator types and range-based `for` loops.

```cpp
// BAD: Creates a COPY of each element in every iteration (can cause TLE for strings/vectors)
for (auto x : v) { ... }

// GOOD: Uses a reference (no copy, fast, allows modifying elements)
for (auto& x : v) { x *= 2; }

// BEST (Read-only): No copy, and prevents accidental modification
for (const auto& x : v) { cout << x << " "; }
```

---

## 2. Iterating Over Containers (`*it` vs `it->second` vs `x.second`)

### The 1-Line Rule
* **If `it` is an ITERATOR** (from `begin()`/`end()`): It acts like a **pointer**.
  * For single values (`vector<int>`, `set<int>`): use **`*it`**.
  * For pairs/maps (`map<int, int>`, `vector<pair<int, int>>`): use **`it->first`** / **`it->second`** (or `(*it).first`).
* **If `x` is a RANGE-BASED LOOP variable** (`for (auto& x : container)`): `x` is the **actual element**, NOT a pointer.
  * For single values: use **`x`** directly (`*x` will cause an error).
  * For pairs/maps: use **`x.first`** / **`x.second`** (`x->first` will cause an error).

| Loop Type | `vector<int>` / `set<int>` | `map<int, int>` / `vector<pair<int, int>>` |
| :--- | :--- | :--- |
| **Iterator Loop** (`auto it = c.begin()...`) | `*it` | `it->first`, `it->second` *(or `(*it).first`)* |
| **Range-Based Loop** (`for (auto& x : c)`) | `x` | `x.first`, `x.second` |
| **Structured Binding** (C++17) | N/A | `for (auto& [k, v] : mpp)` $\rightarrow$ `k`, `v` |

### Iteration Examples by Container

#### 1. `vector` / `deque` / `string`
```cpp
vector<int> v = {10, 20, 30};

// Method 1: Index-based (when you need the index 'i')
for (int i = 0; i < (int)v.size(); i++) {
    cout << v[i] << " ";
}

// Method 2: Range-based for loop (Cleanest)
for (const auto& x : v) {
    cout << x << " ";
}

// Method 3: Iterator-based
for (auto it = v.begin(); it != v.end(); it++) {
    cout << *it << " ";
}

// Method 4: Reverse iteration (Note: still uses it++!)
for (auto it = v.rbegin(); it != v.rend(); it++) {
    cout << *it << " "; // 30 20 10
}
```

#### 2. `set` / `multiset` / `unordered_set`
*(Note: Indexing like `st[i]` is not supported. Also, `unordered_set` does not support `rbegin()`/`rend()`.)*
```cpp
set<int> st = {10, 20, 30};

// Method 1: Range-based (elements in a set are const and cannot be modified)
for (const auto& x : st) {
    cout << x << " ";
}

// Method 2: Iterator-based
for (auto it = st.begin(); it != st.end(); it++) {
    cout << *it << " ";
}

// Method 3: Reverse (Only for set / multiset, NOT unordered_set)
for (auto it = st.rbegin(); it != st.rend(); it++) {
    cout << *it << " ";
}
```

#### 3. `map` / `unordered_map`
*(Each element is internally stored as `pair<const Key, Value>`.)*
```cpp
map<string, int> mpp = {{"apple", 2}, {"banana", 5}};

// Method 1: Structured Binding (C++17 - Cleanest)
for (const auto& [key, val] : mpp) {
    cout << key << " -> " << val << "\n";
}

// Method 2: Range-based (x is a pair, so use the dot '.' operator)
for (const auto& x : mpp) {
    cout << x.first << " -> " << x.second << "\n";
}

// Method 3: Iterator-based (it is an iterator, so use the arrow '->' operator)
for (auto it = mpp.begin(); it != mpp.end(); it++) {
    cout << it->first << " -> " << it->second << "\n";
}
```

#### 4. `stack`, `queue`, `priority_queue` (Container Adapters)
These containers **do not have iterators**. You cannot use range-based `for` loops or `.begin()` on them. The only way to traverse them is by repeatedly accessing the top/front element and popping it.

```cpp
// Stack / Priority Queue
while (!st.empty()) {
    cout << st.top() << " ";
    st.pop();
}

// Queue
while (!q.empty()) {
    cout << q.front() << " ";
    q.pop();
}
```

---

## 3. Internal Working & Time Complexities

### Why do `unordered_set` and `unordered_map` have $O(1)$ average and $O(N)$ worst-case time?
* **Internal Data Structure:** **Hash Table** (an array of buckets).
* **How it works:** A hash function converts your key/element into a bucket index.
  * **Average Case ($O(1)$):** Each bucket holds only 1–2 elements, allowing direct lookup.
  * **Worst Case ($O(N)$ — Hash Collisions):** If many **different** elements map to the **same bucket**, they form a **Linked List** inside that bucket.

#### Example: How can `unordered_set` hit $O(N)$ if it only stores unique elements?
Suppose a hash table has 10 buckets (0 to 9) and uses the hash function `hash(x) = x % 10`.
If you insert the **unique** elements `10, 20, 30, 40, 50`:
* All of them are distinct (no duplicates).
* However, `x % 10 == 0` for every single one of them!
* **Bucket 0** becomes a linked list: `10 -> 20 -> 30 -> 40 -> 50`.
* Now, calling `us.find(50)` or `us.insert(60)` requires traversing the entire linked list in Bucket 0, taking **$O(N)$ time**.

> **Competitive Programming Tip:** Platforms like Codeforces often include anti-hash test cases designed to trigger collisions in C++'s default `unordered_map` / `unordered_set`, causing TLE. When in doubt, prefer `map` / `set` or use a custom hash.

### Why don't `set` and `map` suffer from collisions?
* **Internal Data Structure:** **Self-Balancing Binary Search Tree (Red-Black Tree)**.
* **How it works:** Elements are stored in sorted order as tree nodes (no hashing involved). Because the tree automatically stays balanced, its height is always $\le 2 \log_2(N)$. Therefore, `insert`, `find`, and `erase` are **guaranteed $O(\log N)$** in all cases.

---

## 4. Important Methods & Time Complexity Cheat Sheet

### 1. `vector<T>` (Dynamic Array)
```cpp
vector<int> v;
v.push_back(10);          // O(1) amortized - Add element to the end
v.pop_back();             // O(1) - Remove last element
v.size();                 // O(1) - Number of elements
v.empty();                // O(1) - Returns true if empty
v.front(); / v.back();    // O(1) - Access first / last element
v.clear();                // O(N) - Removes all elements (capacity remains unchanged)
v.resize(n, 0);           // O(N) - Resizes to n, fills new slots with 0
v.insert(v.begin()+1, 5); // O(N) - Inserts 5 at index 1 (shifts elements)
v.erase(v.begin()+1);     // O(N) - Deletes element at index 1 (shifts elements)
```

### 2. `deque<T>` (Double-Ended Queue)
*(Supports all `vector` operations plus $O(1)$ front operations)*
```cpp
deque<int> dq;
dq.push_back(10);         // O(1)
dq.push_front(5);         // O(1) - Takes O(N) in vector!
dq.pop_back();            // O(1)
dq.pop_front();           // O(1)
dq[i];                    // O(1) - Random access supported
```

### 3. `stack<T>` (LIFO) & `queue<T>` (FIFO)
```cpp
// Stack
stack<int> st;
st.push(10);              // O(1)
st.pop();                 // O(1) - Removes top element (returns void!)
st.top();                 // O(1) - Returns top element
st.size(); / st.empty();  // O(1)

// Queue
queue<int> q;
q.push(10);               // O(1) - Add to back
q.pop();                  // O(1) - Remove from front
q.front(); / q.back();    // O(1) - Access front / back element
q.size(); / q.empty();    // O(1)
```

### 4. `priority_queue<T>` (Binary Heap)
```cpp
priority_queue<int> pq;   // Default: Max-Heap
pq.push(10);              // O(log N)
pq.pop();                 // O(log N) - Removes the top element
pq.top();                 // O(1) - Accesses the largest (or smallest in Min-Heap)
pq.size(); / pq.empty();  // O(1)
```

### 5. `set<T>` / `multiset<T>` (Sorted, Red-Black Tree)
```cpp
set<int> s;
s.insert(10);             // O(log N)
s.erase(10);              // O(log N) - Erases by value (removes ALL copies in multiset!)
s.erase(it);              // O(1) amortized - Erases by iterator (removes 1 copy in multiset)
s.find(10);               // O(log N) - Returns iterator (or s.end() if not found)
s.count(10);              // O(log N) in set (0 or 1); O(log N + k) in multiset
s.lower_bound(10);        // O(log N) - First element >= 10
s.upper_bound(10);        // O(log N) - First element > 10
```
*(Note: `unordered_set` has `insert`, `erase`, `find`, `count` in $O(1)$ avg / $O(N)$ worst, but does **not** have `lower_bound` or `upper_bound`.)*

### 6. `map<K, V>` / `unordered_map<K, V>` (Key-Value Pairs)
```cpp
map<string, int> m;
m["abc"] = 5;             // O(log N) - Insert or update
m.insert({"xyz", 10});    // O(log N) - Does NOT overwrite if key already exists
m.erase("abc");           // O(log N) - Erase by key
m.find("abc");            // O(log N) - Returns iterator (or m.end() if not found)
m.count("abc");           // O(log N) - Returns 1 if key exists, else 0
m.lower_bound("abc");     // O(log N) - Only in ordered map (NOT unordered_map)
```
*(Note: `unordered_map` has `[]`, `insert`, `erase`, `find`, `count` in $O(1)$ avg / $O(N)$ worst.)*

---

## 5. Common Traps & Edge Cases

### Trap 1: STL Algorithms Only See the Given Range `[start, end)`
Algorithms like `find`, `lower_bound`, and `upper_bound` do not know anything about the underlying container. If an element is not found, they return the **`end` iterator you passed to them** (not necessarily `v.end()`).

```cpp
vector<int> v = {10, 20, 30, 40, 50};
// Searching only in the first 3 elements: [10, 20, 30)
auto it = lower_bound(v.begin(), v.begin() + 3, 35);

// Here, it == v.begin() + 3, NOT v.end()!
if (it == v.begin() + 3) {
    cout << "Not found in this subrange!\n";
}
```

### Trap 2: Using `std::lower_bound` on `set`/`map` is $O(N)$!
```cpp
set<int> st = {1, 5, 10, 20};

// BAD: O(N) time! Since set iterators are not random-access,
// std::lower_bound has to step through nodes one by one.
auto it1 = lower_bound(st.begin(), st.end(), 10);

// GOOD: O(log N) time! Always use the member function.
auto it2 = st.lower_bound(10);
```

### Trap 3: Accidental Insertion with `map[key]`
```cpp
map<int, int> mpp;

// BAD: If key 5 does not exist, mpp[5] = 0 is AUTOMATICALLY CREATED!
if (mpp[5] == 0) { ... }

// GOOD: Always use find() or count() to check existence
if (mpp.find(5) != mpp.end()) { ... }
// Or in C++20: if (mpp.contains(5))
```

### Trap 4: `multiset::erase(val)` vs `multiset::erase(iterator)`
```cpp
multiset<int> ms = {10, 10, 10, 20};

// BAD: Deletes ALL occurrences of 10 -> {20}
ms.erase(10);

// GOOD: Deletes only ONE occurrence of 10 -> {10, 10, 20}
auto it = ms.find(10);
if (it != ms.end()) { // MANDATORY check! Calling ms.erase(ms.end()) causes a crash.
    ms.erase(it);
}
```

### Trap 5: Unsigned Underflow with `v.size() - 1`
`v.size()` returns `size_t` (an **unsigned** integer).
```cpp
vector<int> v; // Empty vector, size = 0

// DANGER! 0 - 1 wraps around to 18446744073709551615 -> Infinite Loop / Segfault!
for (int i = 0; i < v.size() - 1; i++) { ... }

// SAFE: Cast to int
for (int i = 0; i < (int)v.size() - 1; i++) { ... }
```

### Trap 6: `priority_queue` — Max-Heap vs Min-Heap Syntax
```cpp
// Default: Max-Heap (largest element on top)
priority_queue<int> max_pq;

// Min-Heap (smallest element on top)
priority_queue<int, vector<int>, greater<int>> min_pq;
```

---

## 6. Custom Comparators (`sort`, `priority_queue`, `set`/`map`)

When the default sorting order isn't enough (e.g., sorting pairs by their second element or adding tie-breakers), we use **Custom Comparators**.

> **Golden Rule (Strict Weak Ordering):**
> **NEVER use `<=` or `>=`** in a comparator! Always use strict `<` or `>`. If `cmp(a, a)` returns `true`, `std::sort` or `set` can crash with a Runtime Error (Segfault).

### 1. Custom Comparator in `std::sort`
**Intuition:** *"Should `a` come BEFORE `b`?"* Return `true` if yes.

```cpp
vector<pair<int, int>> v = {{1, 5}, {2, 3}, {1, 2}};

// Goal: First ascending; if first is tied, second DESCENDING
// Method A: Lambda Function (Recommended)
sort(v.begin(), v.end(), [](const pair<int, int>& a, const pair<int, int>& b) {
    if (a.first != b.first) return a.first < b.first; // smaller first comes first
    return a.second > b.second;                       // larger second comes first
});

// Method B: Standalone Boolean Function
bool cmp(const pair<int, int>& a, const pair<int, int>& b) {
    if (a.first != b.first) return a.first < b.first;
    return a.second > b.second;
}
sort(v.begin(), v.end(), cmp);
```

### 2. Custom Comparator in `priority_queue` (REVERSED Logic!)
In `priority_queue`, the comparator logic is the **exact opposite** of `std::sort`.
Returning `true` means: *"`a` has LOWER priority than `b` (so `b` goes to the top)."*
*(This is why `less<int>` (`a < b`) creates a Max-Heap, and `greater<int>` (`a > b`) creates a Min-Heap.)*

```cpp
// Goal: Min-Heap based on pair.second (smaller second element on TOP)
struct Compare {
    bool operator()(const pair<int, int>& a, const pair<int, int>& b) const {
        return a.second > b.second; // Reversed sign! Smaller second goes to top
    }
};

priority_queue<pair<int, int>, vector<pair<int, int>>, Compare> pq;
```

### 3. Custom Comparator in `set` / `map` (Same as `std::sort`)
In `set` and `map`, the comparator is passed as a **struct type**, and marking `operator()` as **`const`** is mandatory. The logic is straightforward, just like `std::sort` (*"Should `a` come before `b`?"*).

```cpp
// Goal: Descending order set (larger element first)
struct Desc {
    bool operator()(int a, int b) const { // 'const' is mandatory!
        return a > b;
    }
};

set<int, Desc> st;
// Or simply use the built-in comparator: set<int, greater<int>> st;
```

> **Important `set` Edge Case:** A `set` considers two elements `a` and `b` to be **equal** if `!cmp(a, b) && !cmp(b, a)`. If your pair comparator only checks `a.first < b.first`, the `set` will treat `{1, 5}` and `{1, 9}` as duplicates and refuse to insert `{1, 9}`! Always include a tie-breaker (like `a.second < b.second`).