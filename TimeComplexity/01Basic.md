## 1. Introduction to DSA & Time Complexity

I'm starting my DSA journey by first understanding **how fast and how big** my programs grow. Code that “works” isn’t enough – I need code that is **efficient**.

- **Data Structures (DS)**: Ways to store and organize data (arrays, lists, stacks, queues, trees, graphs, hash maps, etc.).
- **Algorithms (A)**: Step‑by‑step procedures that operate on data structures to solve problems.
- **Goal**: For a given problem, pick the **right DS** + **right algorithm** so that time and memory scale well as input size grows.

---

## 2. Why Time Complexity?

Running an algorithm on my laptop and saying “it feels fast” is not enough. I need a **machine‑independent** way to compare algorithms.

- Input size is usually denoted by **\( n \)**.
- Time complexity tells me **how the runtime grows as \( n \) grows**, not the exact milliseconds.
- I ignore:
  - Actual CPU speed, language, compiler, OS.
  - Constant factors and low‑order terms.

So time complexity is a **mathematical model** of performance, not a stopwatch reading.

---

## 3. Big‑O Notation (Upper Bound)

Big‑O describes the **worst‑case growth rate** of an algorithm.

- **Definition (intuitive)**:  
  An algorithm is **\( O(f(n)) \)** if, beyond some point, its runtime grows at most like a constant multiple of \( f(n) \).
- I mostly use Big‑O to answer:  
  “If I double \( n \), how badly does the time blow up?”

### Common Big‑O Classes (from best to worst)

- **\( O(1) \)** – Constant time  
  - Operations that don’t depend on \( n \): accessing `arr[i]`, a simple arithmetic operation, swapping two variables.

- **\( O(\log n) \)** – Logarithmic  
  - Each step cuts the problem size by a constant factor.  
  - Example: binary search on a sorted array.

- **\( O(n) \)** – Linear  
  - One pass over the data.  
  - Example: finding max/min in an array once, checking if an element exists by scanning.

- **\( O(n \log n) \)** – “Linearithmic”  
  - Very common in efficient sorting and divide‑and‑conquer algorithms.  
  - Example: merge sort, quicksort (average), heapsort.

- **\( O(n^2) \)** – Quadratic  
  - Nested loops over the same data.  
  - Example: naive bubble sort, checking all pairs in an array.

- **\( O(2^n) \)** – Exponential  
  - Typically from trying all subsets or all combinations.  
  - Example: brute force subset generation, some naive recursion/DP.

- **\( O(n!) \)** – Factorial  
  - Permutations of \( n \) elements; usually impractical for even moderate \( n \).

Rule of thumb:  
**If \( n \) is big (like \( 10^5 \) or \( 10^6 \)), I usually need \( O(n \log n) \) or better.**

---

## 4. How to Derive Time Complexity (Step by Step)

When I see code, I:

1. **Count basic operations** (roughly) inside loops/conditions.
2. **Express them in terms of \( n \)**.
3. **Keep the dominant term** and drop constants.

### Simple examples

- **Single loop**

```python
for i in range(n):
    # constant work
    ...
```

- Runs **\( n \)** times → **\( O(n) \)**.

- **Two nested loops**

```python
for i in range(n):
    for j in range(n):
        # constant work
        ...
```

- Inner loop does \( n \) operations, outer loop repeats that \( n \) times → \( n \times n = n^2 \) → **\( O(n^2) \)**.

- **Logarithmic pattern**

```python
while n > 0:
    n //= 2
```

- \( n \) becomes \( n/2, n/4, n/8, \dots \) until it reaches 1.  
  Number of steps ≈ \(\log_2 n\) → **\( O(\log n) \)**.

---

## 5. Best, Worst, Average Case

Algorithms can behave differently depending on the input:

- **Worst case**: maximum time for any input of size \( n \).  
  - This is what Big‑O usually describes.
- **Best case**: minimum time. Often less useful alone.
- **Average case**: expected time over typical/random inputs.

Example: **linear search** in an array of size \( n \):

- Best: element is at index 0 → **\( O(1) \)**.
- Worst: element not present (or at end) → **\( O(n) \)**.
- Average: about halfway → still **\( O(n) \)**.

---

## 6. Time vs Space Complexity

While time complexity measures **time**, space complexity measures **extra memory** used (besides the input).

- **Time complexity**: How many steps?  
- **Space complexity**: How much extra memory?

Examples:

- A function that just uses a few variables → **\( O(1) \)** extra space.
- A recursion that goes depth \( n \) → **\( O(n) \)** space in the call stack.
- Creating a new array of size \( n \) → **\( O(n) \)** extra space.

Usually, I’m trying to **balance time and space**:

- Sometimes I trade more space to get better time (e.g., using a hash map).

---

## 7. Practical Notes as a Student

- I should **always** ask:
  - What is the **input size \( n \)** here?
  - How many loops or recursive calls depend on \( n \)?
  - Does each loop shrink the problem (log), scan once (n), or combine both (n log n)?
- For competitive programming / interviews:
  - \( n \approx 10^5 \) → aim for **\( O(n) \)** or **\( O(n \log n) \)**.
  - \( n \approx 10^3 \) → **\( O(n^2) \)** is often okay.
  - **Avoid** \( O(2^n) \), \( O(n!) \) unless \( n \) is very small.

My goal from this chapter:  
When I look at any piece of code, I should be able to **quickly approximate its time complexity** and judge if it will scale.


