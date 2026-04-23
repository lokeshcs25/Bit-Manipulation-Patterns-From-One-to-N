# 🔢 Bit Manipulation Patterns — From One to N

> A curated, structured guide to mastering **Bit Manipulation** — from absolute basics to advanced competitive-level problems.
> Every pattern has a concept explanation, visual intuition, JavaScript template, and hand-picked LeetCode problems.

---

## 📌 Table of Contents

| # | Pattern | Difficulty |
|---|---------|------------|
| 1 | [Bit Basics — Read, Set, Clear, Toggle](#1-bit-basics--read-set-clear-toggle) | 🟢 Beginner |
| 2 | [Check Even / Odd & Powers of Two](#2-check-even--odd--powers-of-two) | 🟢 Beginner |
| 3 | [XOR Tricks — Find Missing / Unique Number](#3-xor-tricks--find-missing--unique-number) | 🟢 Beginner |
| 4 | [Count Set Bits (Popcount)](#4-count-set-bits-popcount) | 🟡 Intermediate |
| 5 | [Bit Masking — Subsets & Combinations](#5-bit-masking--subsets--combinations) | 🟡 Intermediate |
| 6 | [Two's Complement & Negative Numbers](#6-twos-complement--negative-numbers) | 🟡 Intermediate |
| 7 | [Bit Tricks for Arithmetic](#7-bit-tricks-for-arithmetic) | 🟡 Intermediate |
| 8 | [Isolate / Manipulate Rightmost Set Bit](#8-isolate--manipulate-rightmost-set-bit) | 🟡 Intermediate |
| 9 | [Bitmask DP](#9-bitmask-dp) | 🟠 Advanced |
| 10 | [XOR on Subarrays / Prefix XOR](#10-xor-on-subarrays--prefix-xor) | 🟠 Advanced |
| 11 | [Bit Manipulation on Strings & Chars](#11-bit-manipulation-on-strings--chars) | 🟠 Advanced |
| 12 | [Advanced: Gray Code, Hamming Distance, Tricks](#12-advanced-gray-code-hamming-distance-tricks) | 🔴 Hard |

---

## 🧠 Core Intuition

Bit Manipulation works directly on **binary representations** of numbers, enabling operations that would otherwise take O(n) or O(n²) to run in **O(1)** or **O(log n)**.

```
Decimal:   13        →  Binary:  1 1 0 1
                                 ↑ ↑ ↑ ↑
                         bit:    3 2 1 0   (0-indexed from right)
```

**When to use it:**
- Problem involves **sets, subsets, or flags** (bitmask)
- Finding **unique, missing, or duplicate** numbers
- Optimizing **space** (store boolean states in a single integer)
- Keywords: *"find the one that appears once"*, *"subset"*, *"XOR"*, *"power of two"*, *"toggle"*, *"bits"*

---

## 📖 Cheat Sheet — All Operators at a Glance

```
Operator  Symbol  Example (a=5=0101, b=3=0011)
────────────────────────────────────────────────
AND         &      5 & 3  = 0101 & 0011 = 0001 = 1
OR          |      5 | 3  = 0101 | 0011 = 0111 = 7
XOR         ^      5 ^ 3  = 0101 ^ 0011 = 0110 = 6
NOT         ~      ~5     = ...11111010  = -6  (two's complement)
Left Shift  <<     5 << 1 = 1010 = 10   (multiply by 2)
Right Shift >>     5 >> 1 = 0010 = 2    (divide by 2)
```

---

## 1. Bit Basics — Read, Set, Clear, Toggle

### 🔑 Concept
Four fundamental single-bit operations. Every advanced bit trick is built on these. Master them first.

```
Read   bit i  →  check if bit i is 1 or 0
Set    bit i  →  force bit i to 1
Clear  bit i  →  force bit i to 0
Toggle bit i  →  flip bit i (0→1 or 1→0)
```

### 📐 Visual
```
n = 13  →  1 1 0 1
               ↑
           bit 2 (0-indexed)

Read   bit 2:  (13 >> 2) & 1   = 11 & 1 = 1      → bit is SET
Set    bit 1:  13 | (1 << 1)   = 1101 | 0010 = 1111 = 15
Clear  bit 3:  13 & ~(1 << 3)  = 1101 & 0111 = 0101 = 5
Toggle bit 2:  13 ^ (1 << 2)   = 1101 ^ 0100 = 1001 = 9
```

### 🧩 Template
```javascript
// Read bit i — is it 1?
function readBit(n, i) {
    return (n >> i) & 1;        // shift i right, check last bit
}

// Set bit i to 1
function setBit(n, i) {
    return n | (1 << i);        // OR with a mask that has only bit i set
}

// Clear bit i to 0
function clearBit(n, i) {
    return n & ~(1 << i);       // AND with a mask that has bit i as 0
}

// Toggle bit i
function toggleBit(n, i) {
    return n ^ (1 << i);        // XOR flips the bit
}

// Update bit i to value v (0 or 1)
function updateBit(n, i, v) {
    return clearBit(n, i) | (v << i);
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits | 🟢 Easy |
| [338](https://leetcode.com/problems/counting-bits/) | Counting Bits | 🟢 Easy |
| [190](https://leetcode.com/problems/reverse-bits/) | Reverse Bits | 🟢 Easy |
| [461](https://leetcode.com/problems/hamming-distance/) | Hamming Distance | 🟢 Easy |
| [1486](https://leetcode.com/problems/xor-operation-in-an-array/) | XOR Operation in an Array | 🟢 Easy |
| [2220](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/) | Minimum Bit Flips to Convert Number | 🟢 Easy |

---

## 2. Check Even / Odd & Powers of Two

### 🔑 Concept
The **last bit** (bit 0) tells you if a number is odd or even. Powers of two have exactly **one bit set**, so `n & (n-1)` removes the only set bit and gives 0.

### 📐 Visual
```
Even / Odd:
  8  = 1000  → last bit = 0 → EVEN
  7  = 0111  → last bit = 1 → ODD

Power of Two:
  8  = 1 0 0 0
  7  = 0 1 1 1
  &  = 0 0 0 0  → zero means 8 IS a power of two ✅

  6  = 1 1 0
  5  = 1 0 1
  &  = 1 0 0  → non-zero means 6 is NOT a power of two ✅
```

### 🧩 Template
```javascript
function isEven(n) {
    return (n & 1) === 0;       // last bit is 0 → even
}

function isOdd(n) {
    return (n & 1) === 1;       // last bit is 1 → odd
}

function isPowerOfTwo(n) {
    return n > 0 && (n & (n - 1)) === 0;   // only one bit set
}

function isPowerOfFour(n) {
    // Power of 4: power of 2 AND the set bit is at an even position
    return n > 0 && (n & (n - 1)) === 0 && (n & 0xAAAAAAAA) === 0;
}

function isPowerOfThree(n) {
    // 3^19 = 1162261467 is largest power of 3 in 32-bit int
    return n > 0 && 1162261467 % n === 0;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [231](https://leetcode.com/problems/power-of-two/) | Power of Two | 🟢 Easy |
| [326](https://leetcode.com/problems/power-of-three/) | Power of Three | 🟢 Easy |
| [342](https://leetcode.com/problems/power-of-four/) | Power of Four | 🟢 Easy |
| [1009](https://leetcode.com/problems/complement-of-base-10-integer/) | Complement of Base 10 Integer | 🟢 Easy |
| [476](https://leetcode.com/problems/number-complement/) | Number Complement | 🟢 Easy |
| [2267](https://leetcode.com/problems/check-if-there-is-a-valid-parenthesis-string-path/) | Check if There is a Valid Parenthesis String Path | 🔴 Hard |

---

## 3. XOR Tricks — Find Missing / Unique Number

### 🔑 Concept
XOR is the most powerful bit trick for finding **unique, missing, or unpaired** elements. Key properties:
```
a ^ a = 0          (same number XORed = 0)
a ^ 0 = a          (XOR with 0 = itself)
XOR is commutative & associative

→ XOR all numbers: duplicates cancel, unique one survives
```

### 📐 Visual
```
Find the number that appears once in [4, 1, 2, 1, 2]:

  4 ^ 1 ^ 2 ^ 1 ^ 2
= 4 ^ (1^1) ^ (2^2)
= 4 ^ 0 ^ 0
= 4 ✅

Find missing number in [0,1,3] (range 0..3):
  XOR all indices: 0^1^2^3 = 0
  XOR all values:  0^1^3   = 2
  Answer: 0 ^ 2 = 2 ✅  (the missing one)
```

### 🧩 Template
```javascript
// Single number — find the element that appears once
function singleNumber(nums) {
    return nums.reduce((xor, n) => xor ^ n, 0);   // all pairs cancel out
}

// Missing number in range [0..n]
function missingNumber(nums) {
    let result = nums.length;                       // start with n
    for (let i = 0; i < nums.length; i++) {
        result ^= i ^ nums[i];                     // XOR index and value
    }
    return result;
}

// Two unique numbers — find both elements that appear once
function singleNumberIII(nums) {
    const xor = nums.reduce((a, b) => a ^ b, 0);  // XOR of both uniques
    const diff = xor & (-xor);                     // isolate rightmost set bit
    let a = 0;

    for (const n of nums) {
        if (n & diff) a ^= n;                      // separate into two groups
    }

    return [a, xor ^ a];
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [136](https://leetcode.com/problems/single-number/) | Single Number | 🟢 Easy |
| [137](https://leetcode.com/problems/single-number-ii/) | Single Number II (appears 3x) | 🟡 Medium |
| [260](https://leetcode.com/problems/single-number-iii/) | Single Number III (two uniques) | 🟡 Medium |
| [268](https://leetcode.com/problems/missing-number/) | Missing Number | 🟢 Easy |
| [287](https://leetcode.com/problems/find-the-duplicate-number/) | Find the Duplicate Number | 🟡 Medium |
| [645](https://leetcode.com/problems/set-mismatch/) | Set Mismatch | 🟢 Easy |
| [1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/) | Count Triplets That Can Form Two Arrays of Equal XOR | 🟡 Medium |

---

## 4. Count Set Bits (Popcount)

### 🔑 Concept
Counting the number of **1 bits** in a number. Three approaches — each progressively better. The Brian Kernighan trick (`n & (n-1)`) removes the **lowest set bit** in one step, so we only loop as many times as there are 1 bits.

### 📐 Visual
```
n = 13 = 1101  →  3 set bits

Brian Kernighan:
  13 & 12  = 1101 & 1100 = 1100 = 12  (removed rightmost 1)  count=1
  12 & 11  = 1100 & 1011 = 1000 = 8   (removed rightmost 1)  count=2
   8 &  7  = 1000 & 0111 = 0000 = 0   (removed rightmost 1)  count=3
  n=0, done. ✅
```

### 🧩 Template
```javascript
// Approach 1 — check each bit (O(32))
function countBits_v1(n) {
    let count = 0;
    while (n) {
        count += n & 1;   // check last bit
        n >>= 1;          // shift right
    }
    return count;
}

// Approach 2 — Brian Kernighan (O(set bits))
function countBits_v2(n) {
    let count = 0;
    while (n) {
        n &= n - 1;   // remove lowest set bit
        count++;
    }
    return count;
}

// Approach 3 — DP for range [0..n] in O(n)
function countingBits(n) {
    const dp = new Array(n + 1).fill(0);
    for (let i = 1; i <= n; i++) {
        dp[i] = dp[i >> 1] + (i & 1);   // dp[i] = dp[i/2] + last bit
    }
    return dp;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits | 🟢 Easy |
| [338](https://leetcode.com/problems/counting-bits/) | Counting Bits | 🟢 Easy |
| [461](https://leetcode.com/problems/hamming-distance/) | Hamming Distance | 🟢 Easy |
| [477](https://leetcode.com/problems/total-hamming-distance/) | Total Hamming Distance | 🟡 Medium |
| [1356](https://leetcode.com/problems/sort-integers-by-the-number-of-1-bits/) | Sort Integers by the Number of 1 Bits | 🟢 Easy |
| [2859](https://leetcode.com/problems/sum-of-values-at-indices-with-k-set-bits/) | Sum of Values at Indices With K Set Bits | 🟢 Easy |

---

## 5. Bit Masking — Subsets & Combinations

### 🔑 Concept
An integer with `n` bits can represent a **subset** of `n` elements — bit `i` being 1 means element `i` is included. Iterating from `0` to `2^n - 1` enumerates **all possible subsets** without recursion.

### 📐 Visual
```
arr = [a, b, c]  →  n=3 elements, 2³=8 subsets

mask = 000 → {}
mask = 001 → {a}
mask = 010 → {b}
mask = 011 → {a,b}
mask = 100 → {c}
mask = 101 → {a,c}
mask = 110 → {b,c}
mask = 111 → {a,b,c}

To check if element i is in subset mask:  (mask >> i) & 1
```

### 🧩 Template
```javascript
// Generate all subsets using bitmask
function allSubsets(arr) {
    const n = arr.length;
    const result = [];

    for (let mask = 0; mask < (1 << n); mask++) {   // 0 to 2^n - 1
        const subset = [];
        for (let i = 0; i < n; i++) {
            if ((mask >> i) & 1) subset.push(arr[i]);  // bit i is set
        }
        result.push(subset);
    }

    return result;
}

// Iterate over all subsets of a given mask (submask enumeration)
function allSubmasks(mask) {
    const submasks = [];
    for (let sub = mask; sub > 0; sub = (sub - 1) & mask) {
        submasks.push(sub);
    }
    submasks.push(0);   // empty subset
    return submasks;
}

// Check if maskA is a subset of maskB
function isSubset(maskA, maskB) {
    return (maskA & maskB) === maskA;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [78](https://leetcode.com/problems/subsets/) | Subsets | 🟡 Medium |
| [90](https://leetcode.com/problems/subsets-ii/) | Subsets II (with duplicates) | 🟡 Medium |
| [1255](https://leetcode.com/problems/maximum-score-words-formed-by-letters/) | Maximum Score Words Formed by Letters | 🔴 Hard |
| [2044](https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/) | Count Number of Maximum Bitwise-OR Subsets | 🟡 Medium |
| [1178](https://leetcode.com/problems/number-of-valid-words-for-each-puzzle/) | Number of Valid Words for Each Puzzle | 🔴 Hard |
| [2305](https://leetcode.com/problems/fair-distribution-of-cookies/) | Fair Distribution of Cookies | 🟡 Medium |

---

## 6. Two's Complement & Negative Numbers

### 🔑 Concept
Computers store negative numbers in **two's complement**. To negate `n`: flip all bits and add 1. The key trick `n & (-n)` uses this to isolate the **lowest set bit**.

```
n    =  6  =  0...0110
-n   = -6  =  1...1010   (two's complement)
n&-n =  6 & -6 = 0...0010  ← isolates rightmost set bit ✅
```

### 📐 Visual
```
n = 12 = 1100

n - 1  = 11 = 1011
n & (n-1)  = 1000   → removed rightmost set bit

-n = -12 = ...10100  (two's complement)
n & (-n) = 0100     → isolated rightmost set bit
```

### 🧩 Template
```javascript
// Isolate the lowest (rightmost) set bit
function lowestSetBit(n) {
    return n & (-n);
}

// Remove the lowest set bit
function removeLowestSetBit(n) {
    return n & (n - 1);
}

// Get position (index) of lowest set bit
function lowestSetBitIndex(n) {
    return Math.log2(n & (-n));
}

// Check if n has exactly one bit set (power of two)
function exactlyOneBitSet(n) {
    return n > 0 && (n & (n - 1)) === 0;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [371](https://leetcode.com/problems/sum-of-two-integers/) | Sum of Two Integers (no + operator) | 🟡 Medium |
| [136](https://leetcode.com/problems/single-number/) | Single Number | 🟢 Easy |
| [260](https://leetcode.com/problems/single-number-iii/) | Single Number III | 🟡 Medium |
| [693](https://leetcode.com/problems/binary-number-with-alternating-bits/) | Binary Number With Alternating Bits | 🟢 Easy |
| [1017](https://leetcode.com/problems/convert-to-base-2/) | Convert to Base -2 | 🟡 Medium |

---

## 7. Bit Tricks for Arithmetic

### 🔑 Concept
Replace slow arithmetic operations with **O(1) bit operations**. These are not just micro-optimizations — in some interview problems they're the expected approach.

```
Multiply by 2     →  n << 1
Divide by 2       →  n >> 1
Multiply by 2^k   →  n << k
Divide by 2^k     →  n >> k
n mod 2^k         →  n & (2^k - 1)
Swap a and b      →  a ^= b; b ^= a; a ^= b;
Absolute value    →  trick using sign bit
```

### 🧩 Template
```javascript
// Multiply / divide by powers of 2
const double = n => n << 1;
const half   = n => n >> 1;
const times8 = n => n << 3;

// Modulo by power of 2
function modPow2(n, k) {
    return n & ((1 << k) - 1);    // n % 2^k
}

// Swap without temp variable
function swap(a, b) {
    a ^= b;
    b ^= a;
    a ^= b;
    return [a, b];
}

// Add two numbers without + operator
function addWithoutPlus(a, b) {
    while (b !== 0) {
        const carry = (a & b) << 1;  // carry bits
        a = a ^ b;                    // sum without carry
        b = carry;
    }
    return a;
}

// Average of two numbers without overflow
function average(a, b) {
    return (a & b) + ((a ^ b) >> 1);
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [371](https://leetcode.com/problems/sum-of-two-integers/) | Sum of Two Integers | 🟡 Medium |
| [29](https://leetcode.com/problems/divide-two-integers/) | Divide Two Integers | 🟡 Medium |
| [50](https://leetcode.com/problems/powx-n/) | Pow(x, n) | 🟡 Medium |
| [1680](https://leetcode.com/problems/concatenation-of-consecutive-binary-numbers/) | Concatenation of Consecutive Binary Numbers | 🟡 Medium |
| [2220](https://leetcode.com/problems/minimum-bit-flips-to-convert-number/) | Minimum Bit Flips to Convert Number | 🟢 Easy |

---

## 8. Isolate / Manipulate Rightmost Set Bit

### 🔑 Concept
A cluster of powerful tricks all revolving around the **rightmost set bit**. These form the foundation of Fenwick Trees, XOR-based solutions, and several hard interview problems.

### 📐 Visual
```
n = 52 = 110100

Operation                Result    Explanation
────────────────────────────────────────────────
n & (-n)    = 000100   isolate rightmost set bit
n & (n-1)   = 110000   turn off rightmost set bit
n | (n+1)   = 110101   turn on rightmost 0 bit
n ^ (n-1)   = 000111   trailing 1s mask
~n & (n+1)  = 000100   isolate rightmost 0 bit position
```

### 🧩 Template
```javascript
// All rightmost bit tricks in one place
const isolateRightmostSetBit  = n => n & (-n);
const turnOffRightmostSetBit  = n => n & (n - 1);
const turnOnRightmost0Bit     = n => n | (n + 1);
const isolateTrailingOnes     = n => n ^ (n - 1);
const isolateRightmost0Bit    = n => ~n & (n + 1);

// Count trailing zeros (position of rightmost set bit)
function countTrailingZeros(n) {
    if (n === 0) return 32;
    let count = 0;
    while ((n & 1) === 0) {
        count++;
        n >>= 1;
    }
    return count;
}

// Check if bits from position i to j are all 0
function bitsAllZero(n, i, j) {
    const mask = ((1 << (j - i + 1)) - 1) << i;
    return (n & mask) === 0;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [260](https://leetcode.com/problems/single-number-iii/) | Single Number III | 🟡 Medium |
| [318](https://leetcode.com/problems/maximum-product-of-word-lengths/) | Maximum Product of Word Lengths | 🟡 Medium |
| [421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Maximum XOR of Two Numbers in an Array | 🟡 Medium |
| [1611](https://leetcode.com/problems/minimum-one-bit-operations-to-make-integers-zero/) | Minimum One Bit Operations to Make Integers Zero | 🔴 Hard |
| [2571](https://leetcode.com/problems/minimum-operations-to-reduce-an-integer-to-0/) | Minimum Operations to Reduce an Integer to 0 | 🟡 Medium |

---

## 9. Bitmask DP

### 🔑 Concept
When `n` is small (≤ 20), we can represent **which items have been visited/used** as a bitmask and use it as a DP state. This turns exponential backtracking into a polynomial DP.

```
State: dp[mask] = best answer when the set of items
       represented by `mask` have been processed

Transition: try adding each unvisited item to mask
  dp[mask | (1<<i)] = f(dp[mask], cost[i])
```

### 📐 Visual
```
Travelling Salesman Problem (small n):
  Cities: 0,1,2,3  →  4 bits → 2^4 = 16 possible states

  dp[0001][0] = 0        (at city 0, visited {0})
  dp[0011][1] = dist[0][1]  (at city 1, visited {0,1})
  dp[0111][2] = min(
       dp[0011][0] + dist[0][2],
       dp[0101][1] + dist[1][2] )
  ...
```

### 🧩 Template
```javascript
// Assign tasks to workers — minimum cost bitmask DP
function assignmentProblem(cost) {
    const n = cost.length;
    const INF = Infinity;
    // dp[mask] = min cost to assign tasks in mask to first popcount(mask) workers
    const dp = new Array(1 << n).fill(INF);
    dp[0] = 0;

    for (let mask = 0; mask < (1 << n); mask++) {
        if (dp[mask] === INF) continue;

        const worker = countSetBits(mask);   // next worker to assign
        if (worker === n) continue;

        for (let task = 0; task < n; task++) {
            if ((mask >> task) & 1) continue;       // task already assigned
            const newMask = mask | (1 << task);
            dp[newMask] = Math.min(dp[newMask], dp[mask] + cost[worker][task]);
        }
    }

    return dp[(1 << n) - 1];
}

function countSetBits(n) {
    let count = 0;
    while (n) { n &= n - 1; count++; }
    return count;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | Shortest Path Visiting All Nodes | 🔴 Hard |
| [1986](https://leetcode.com/problems/minimum-number-of-work-sessions-to-finish-the-tasks/) | Minimum Number of Work Sessions to Finish the Tasks | 🟡 Medium |
| [2305](https://leetcode.com/problems/fair-distribution-of-cookies/) | Fair Distribution of Cookies | 🟡 Medium |
| [1125](https://leetcode.com/problems/smallest-sufficient-team/) | Smallest Sufficient Team | 🔴 Hard |
| [1434](https://leetcode.com/problems/number-of-ways-to-wear-different-hats-to-each-other/) | Number of Ways to Wear Different Hats | 🔴 Hard |
| [2002](https://leetcode.com/problems/maximum-product-of-the-length-of-two-palindromic-subsequences/) | Maximum Product of the Length of Two Palindromic Subsequences | 🟡 Medium |

---

## 10. XOR on Subarrays / Prefix XOR

### 🔑 Concept
Just like prefix sums, **prefix XOR** lets you compute the XOR of any subarray in O(1). Key identity:

```
XOR(arr[l..r]) = prefixXOR[r] ^ prefixXOR[l-1]

Because: (a ^ b) ^ b = a
→ The elements outside [l..r] cancel each other out
```

### 📐 Visual
```
arr    = [3, 1, 4, 1, 5]
prefix = [0, 3, 2, 6, 7, 2]
          ↑
         (0 XOR nothing)

XOR of arr[1..3] = prefix[4] ^ prefix[1] = 7 ^ 3 = 4
Check: 1 ^ 4 ^ 1 = 4 ✅
```

### 🧩 Template
```javascript
// Build prefix XOR array
function buildPrefixXOR(arr) {
    const prefix = new Array(arr.length + 1).fill(0);
    for (let i = 0; i < arr.length; i++) {
        prefix[i + 1] = prefix[i] ^ arr[i];
    }
    return prefix;
}

// Query XOR of subarray [l, r] (0-indexed)
function queryXOR(prefix, l, r) {
    return prefix[r + 1] ^ prefix[l];
}

// Count subarrays with XOR equal to target
function countSubarraysXOR(arr, target) {
    const prefixCount = new Map();
    prefixCount.set(0, 1);
    let xor = 0, count = 0;

    for (const n of arr) {
        xor ^= n;
        count += (prefixCount.get(xor ^ target) || 0);  // xor ^ target seen before
        prefixCount.set(xor, (prefixCount.get(xor) || 0) + 1);
    }

    return count;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [1310](https://leetcode.com/problems/xor-queries-of-a-subarray/) | XOR Queries of a Subarray | 🟡 Medium |
| [1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/) | Count Triplets That Can Form Two Arrays of Equal XOR | 🟡 Medium |
| [1738](https://leetcode.com/problems/find-kth-largest-xor-coordinate-value/) | Find Kth Largest XOR Coordinate Value | 🟡 Medium |
| [2429](https://leetcode.com/problems/minimize-xor/) | Minimize XOR | 🟡 Medium |
| [2527](https://leetcode.com/problems/find-xor-beauty-of-array/) | Find XOR-Beauty of Array | 🟡 Medium |
| [1829](https://leetcode.com/problems/maximum-xor-for-each-query/) | Maximum XOR for Each Query | 🟡 Medium |

---

## 11. Bit Manipulation on Strings & Chars

### 🔑 Concept
Characters can be treated as integers. Lowercase letters `a-z` fit in **5 bits** (26 values), so an entire set of lowercase letters fits in a **32-bit integer**. Use this to build character masks, detect anagrams, and solve word problems without HashMaps.

```
'a' - 'a' = 0  → bit 0
'b' - 'a' = 1  → bit 1
...
'z' - 'a' = 25 → bit 25

mask for "abc" = (1<<0)|(1<<1)|(1<<2) = 0b111 = 7
```

### 🧩 Template
```javascript
// Build bitmask for a word (lowercase letters only)
function wordMask(word) {
    let mask = 0;
    for (const ch of word) {
        mask |= 1 << (ch.charCodeAt(0) - 97);  // 'a'=0, 'b'=1, ...
    }
    return mask;
}

// Check if two words share any common character
function hasCommonChar(wordA, wordB) {
    return (wordMask(wordA) & wordMask(wordB)) !== 0;
}

// Toggle case — uppercase ↔ lowercase using XOR with space (bit 5)
function toggleCase(ch) {
    return String.fromCharCode(ch.charCodeAt(0) ^ 32);
}

// Convert to uppercase — clear bit 5
function toUpper(ch) {
    return String.fromCharCode(ch.charCodeAt(0) & ~32);
}

// Convert to lowercase — set bit 5
function toLower(ch) {
    return String.fromCharCode(ch.charCodeAt(0) | 32);
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [318](https://leetcode.com/problems/maximum-product-of-word-lengths/) | Maximum Product of Word Lengths | 🟡 Medium |
| [1178](https://leetcode.com/problems/number-of-valid-words-for-each-puzzle/) | Number of Valid Words for Each Puzzle | 🔴 Hard |
| [1255](https://leetcode.com/problems/maximum-score-words-formed-by-letters/) | Maximum Score Words Formed by Letters | 🔴 Hard |
| [2135](https://leetcode.com/problems/count-words-obtained-after-adding-a-letter/) | Count Words Obtained After Adding a Letter | 🟡 Medium |
| [2351](https://leetcode.com/problems/first-letter-to-appear-twice/) | First Letter to Appear Twice | 🟢 Easy |
| [3011](https://leetcode.com/problems/find-if-array-can-be-sorted/) | Find if Array Can Be Sorted | 🟡 Medium |

---

## 12. Advanced: Gray Code, Hamming Distance, Tricks

### 🔑 Concept
Advanced bit patterns that appear in hard problems:

- **Gray Code** — sequence where adjacent numbers differ by exactly 1 bit
- **Hamming Distance** — number of positions where two numbers differ (popcount of XOR)
- **Bit reversal** — reverse all 32 bits of a number
- **Trie on bits** — maximize XOR using a binary trie

### 📐 Visual
```
Gray Code sequence (n=3):
  000 → 001 → 011 → 010 → 110 → 111 → 101 → 100
  Each step flips exactly 1 bit ✅

  Formula: gray(i) = i ^ (i >> 1)
  gray(0)=0, gray(1)=1, gray(2)=3, gray(3)=2 ...

Hamming Distance between 1 (001) and 4 (100):
  001 ^ 100 = 101  →  popcount(101) = 2  ✅
```

### 🧩 Template
```javascript
// Gray code — nth Gray code number
function grayCode(n) {
    const result = [];
    for (let i = 0; i < (1 << n); i++) {
        result.push(i ^ (i >> 1));
    }
    return result;
}

// Hamming distance between x and y
function hammingDistance(x, y) {
    let xor = x ^ y;
    let count = 0;
    while (xor) {
        xor &= xor - 1;   // Brian Kernighan
        count++;
    }
    return count;
}

// Reverse all 32 bits
function reverseBits(n) {
    n = ((n & 0xFFFF0000) >>> 16) | ((n & 0x0000FFFF) << 16);
    n = ((n & 0xFF00FF00) >>> 8)  | ((n & 0x00FF00FF) << 8);
    n = ((n & 0xF0F0F0F0) >>> 4)  | ((n & 0x0F0F0F0F) << 4);
    n = ((n & 0xCCCCCCCC) >>> 2)  | ((n & 0x33333333) << 2);
    n = ((n & 0xAAAAAAAA) >>> 1)  | ((n & 0x55555555) << 1);
    return n >>> 0;   // convert to unsigned 32-bit
}

// Maximum XOR of two numbers — binary Trie approach
function findMaximumXOR(nums) {
    let max = 0, mask = 0;

    for (let i = 31; i >= 0; i--) {
        mask |= (1 << i);
        const prefixes = new Set(nums.map(n => n & mask));
        const candidate = max | (1 << i);

        for (const prefix of prefixes) {
            if (prefixes.has(candidate ^ prefix)) {
                max = candidate;
                break;
            }
        }
    }

    return max;
}
```

### 📚 LeetCode Problems

| # | Problem | Difficulty |
|---|---------|------------|
| [89](https://leetcode.com/problems/gray-code/) | Gray Code | 🟡 Medium |
| [461](https://leetcode.com/problems/hamming-distance/) | Hamming Distance | 🟢 Easy |
| [477](https://leetcode.com/problems/total-hamming-distance/) | Total Hamming Distance | 🟡 Medium |
| [190](https://leetcode.com/problems/reverse-bits/) | Reverse Bits | 🟢 Easy |
| [421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Maximum XOR of Two Numbers in an Array | 🟡 Medium |
| [1611](https://leetcode.com/problems/minimum-one-bit-operations-to-make-integers-zero/) | Minimum One Bit Operations to Make Integers Zero | 🔴 Hard |
| [2683](https://leetcode.com/problems/neighboring-bitwise-xor/) | Neighboring Bitwise XOR | 🟡 Medium |

---

## 🗺️ Pattern Decision Tree

```
Are you checking a property of a SINGLE number?
├── Even/Odd, Power of 2/4 → Pattern 2
├── Count 1 bits → Pattern 4
└── Read/Set/Clear/Toggle a bit → Pattern 1

Are you finding a UNIQUE or MISSING number?
└── YES → Pattern 3: XOR tricks

Is the problem about SUBSETS or STATE TRACKING?
├── Enumerate all subsets → Pattern 5: Bitmask
└── DP over subsets (small n ≤ 20) → Pattern 9: Bitmask DP

Are you doing ARITHMETIC without operators?
└── YES → Pattern 7: Bit tricks for arithmetic

Is the problem on SUBARRAYS with XOR condition?
└── YES → Pattern 10: Prefix XOR

Is the input STRINGS or CHARACTERS?
└── YES → Pattern 11: Bit manipulation on strings

Is the problem about the RIGHTMOST SET BIT?
└── YES → Pattern 8: Isolate / manipulate rightmost bit

Is the problem about TWO'S COMPLEMENT or NEGATION?
└── YES → Pattern 6: Two's complement

Is it GRAY CODE, HAMMING DISTANCE, or XOR MAXIMIZATION?
└── YES → Pattern 12: Advanced tricks
```

---

## ⚡ Quick Reference — Most Used Tricks

```javascript
// ── Single-line power tricks ──────────────────────────────────────────────
n & 1              // check if odd
n & (n-1)          // remove lowest set bit
n & (-n)           // isolate lowest set bit
n ^ n              // = 0  (cancel same numbers)
a ^ b ^ a          // = b  (cancel a)
n >> 1             // divide by 2
n << 1             // multiply by 2
~n + 1             // negate n (two's complement)
(1 << k)           // 2^k
(1 << k) - 1       // k ones: 0...0111...1
n | (1 << i)       // set bit i
n & ~(1 << i)      // clear bit i
n ^ (1 << i)       // toggle bit i
(n >> i) & 1       // read bit i
```

---

## ⚡ Quick Complexity Reference

| Pattern | Time | Space |
|---------|------|-------|
| Bit Basics (read/set/clear/toggle) | O(1) | O(1) |
| Even/Odd, Power of 2 | O(1) | O(1) |
| XOR Tricks (unique/missing) | O(n) | O(1) |
| Count Set Bits (single number) | O(log n) | O(1) |
| Counting Bits (range 0..n) | O(n) | O(n) |
| Bitmask Subsets | O(2ⁿ × n) | O(2ⁿ) |
| Two's Complement tricks | O(1) | O(1) |
| Bit Arithmetic | O(log n) | O(1) |
| Rightmost Bit Tricks | O(1) | O(1) |
| Bitmask DP | O(2ⁿ × n) | O(2ⁿ) |
| Prefix XOR | O(n) | O(n) |
| String Bitmask | O(n × L) | O(n) |
| Gray Code / Hamming | O(n) | O(1) |

---

## 🏆 Curated Must-Solve List (Top 25)

| # | Problem | Pattern | Company Tags |
|---|---------|---------|--------------|
| [29](https://leetcode.com/problems/divide-two-integers/) | Divide Two Integers | Arithmetic | Google, Amazon |
| [78](https://leetcode.com/problems/subsets/) | Subsets | Bitmask | Meta, Amazon |
| [89](https://leetcode.com/problems/gray-code/) | Gray Code | Advanced | Amazon |
| [136](https://leetcode.com/problems/single-number/) | Single Number | XOR | Amazon, Meta |
| [137](https://leetcode.com/problems/single-number-ii/) | Single Number II | XOR | Google |
| [190](https://leetcode.com/problems/reverse-bits/) | Reverse Bits | Advanced | Apple, Amazon |
| [191](https://leetcode.com/problems/number-of-1-bits/) | Number of 1 Bits | Popcount | Microsoft |
| [231](https://leetcode.com/problems/power-of-two/) | Power of Two | Even/Odd | Amazon |
| [260](https://leetcode.com/problems/single-number-iii/) | Single Number III | XOR | Google |
| [268](https://leetcode.com/problems/missing-number/) | Missing Number | XOR | Google, Meta |
| [318](https://leetcode.com/problems/maximum-product-of-word-lengths/) | Maximum Product of Word Lengths | Strings | Amazon |
| [338](https://leetcode.com/problems/counting-bits/) | Counting Bits | Popcount | Meta, Amazon |
| [371](https://leetcode.com/problems/sum-of-two-integers/) | Sum of Two Integers | Arithmetic | Meta, Amazon |
| [421](https://leetcode.com/problems/maximum-xor-of-two-numbers-in-an-array/) | Maximum XOR of Two Numbers | Advanced | Google |
| [461](https://leetcode.com/problems/hamming-distance/) | Hamming Distance | Advanced | Meta |
| [477](https://leetcode.com/problems/total-hamming-distance/) | Total Hamming Distance | Advanced | Google |
| [645](https://leetcode.com/problems/set-mismatch/) | Set Mismatch | XOR | Amazon |
| [847](https://leetcode.com/problems/shortest-path-visiting-all-nodes/) | Shortest Path Visiting All Nodes | Bitmask DP | Google |
| [1125](https://leetcode.com/problems/smallest-sufficient-team/) | Smallest Sufficient Team | Bitmask DP | Google |
| [1178](https://leetcode.com/problems/number-of-valid-words-for-each-puzzle/) | Number of Valid Words for Each Puzzle | Strings | Meta |
| [1310](https://leetcode.com/problems/xor-queries-of-a-subarray/) | XOR Queries of a Subarray | Prefix XOR | Amazon |
| [1442](https://leetcode.com/problems/count-triplets-that-can-form-two-arrays-of-equal-xor/) | Count Triplets — Equal XOR | Prefix XOR | Google |
| [1611](https://leetcode.com/problems/minimum-one-bit-operations-to-make-integers-zero/) | Minimum One Bit Operations | Advanced | Google |
| [2044](https://leetcode.com/problems/count-number-of-maximum-bitwise-or-subsets/) | Count Maximum Bitwise-OR Subsets | Bitmask | Amazon |
| [2305](https://leetcode.com/problems/fair-distribution-of-cookies/) | Fair Distribution of Cookies | Bitmask DP | Meta |

---

## 📅 Study Plan

| Week | Focus | Patterns |
|------|-------|----------|
| Week 1 | Foundation — single number operations | Patterns 1, 2 |
| Week 2 | XOR magic & popcount | Patterns 3, 4 |
| Week 3 | Bitmask subsets & two's complement | Patterns 5, 6 |
| Week 4 | Arithmetic tricks & rightmost bit | Patterns 7, 8 |
| Week 5 | Prefix XOR & string bitmask | Patterns 10, 11 |
| Week 6 | Bitmask DP & advanced | Patterns 9, 12 |
| Week 7 | Mock interviews | Top 25 Must-Solve List |

---

## 🔗 Related Repos

> Build your complete DSA pattern library:

-  Sliding Window Patterns (https://github.com/lokeshcs25/Sliding-Window-Patterns-From-One-to-N)
-  Two Pointer Patterns(https://github.com/lokeshcs25/Two-Pointer-Patterns-From-Zero-to-N)
-  Binary Search Patterns (https://github.com/lokeshcs25/Binary-Search-Patterns-From-One-to-N)
-  **Bit Manipulation Patterns** ← You are here
-  Tree Traversal Patterns — *Coming soon*
-  Dynamic Programming Patterns — *Coming soon*
-  Graph Patterns — *Coming soon*

---

## ⭐ Star this repo if it helped you!

> Part of a complete DSA patterns series. One pattern at a time, all the way to FAANG. Good luck! 🚀
