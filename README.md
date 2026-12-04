# Variant 5: Min 2-Group Difference (Take / Skip)

---

## 1. What This Variant Is About (Layer 1 — The Unmasking)

Whenever a problem asks you to split **all** items into **two groups** ($S_1$ and $S_2$) so that the two groups are as **balanced as possible** (minimizing $|S_1 - S_2|$), you do **not** need to track both groups.

### The Core Math Trick
Because every item goes into either Group 1 or Group 2:

$$S_1 + S_2 = \text{total}$$

That means $S_2 = \text{total} - S_1$. Substitute that into the difference:

$$|S_1 - S_2| = |\text{total} - 2 \times S_1|$$

Now pick $S_1$ to always be the **smaller** (or equal) group. Then $S_1 \le \lfloor \text{total} / 2 \rfloor$, and the absolute value bars disappear:

$$\text{Difference} = \text{total} - 2 \times S_1$$

To make $\text{total} - 2 \times S_1$ as **small** as possible, you want $S_1$ to be as **large** as possible without crossing $\lfloor \text{total} / 2 \rfloor$.

> **Layer 1 One-Liner:**  
> *"Split all items into two groups with minimum difference"* $\iff$ *"Pack ONE knapsack of capacity $\text{cap} = \lfloor \text{total} / 2 \rfloor$ to get the **maximum possible sum** $\le \text{cap}$, then return $\text{total} - 2 \times \text{best}$."*

### Common Disguises You Will See
* Splitting weights, tasks, or people into two teams/trucks/servers.
* Assigning `+` or `-` to every number to end as close to `0` as possible.
* Repeatedly colliding/canceling two elements so the leftover is minimized.
* Flipping two-sided items (top vs. bottom) to make the two sides match.

---

## 2. Exact Watchman Anatomy (Layer 2 — Mental Clarity)

Once unmasked, Variant 5 is simply **Classic 0/1 Knapsack where each item's value equals its own weight** (`value[i] = weight[i] = arr[i]`).

### A. State (What the Watchman Receives)
`helper(index, cap)`
* **`index`**: Which item we are deciding on right now (`0` to `n`).
* **`cap`**: How much remaining space is left in the single knapsack (starts at `total / 2`).
* **Contract (What the Watchman Returns):** The **maximum sum** achievable using items from `index` to `n - 1` without exceeding `cap`.

### B. Base Case (Why There Is NO `NEG_INF` Here!)
```java
if (index == arr.length || cap == 0) {
    return 0;
}
```
* **Why `0` instead of `NEG_INF`?**  
  In Variant 3 (Exact-Target), failing to hit `rem == 0` is illegal, so you must poison dead ends with `NEG_INF`.  
  Here, **every subset with sum $\le \text{cap}$ is legal!** Even picking nothing (sum `0`) is a valid split (one group gets `0`, the other gets `total`). When you run out of items (`index == n`) or fill the bag completely (`cap == 0`), there is simply `0` more sum you can collect ahead.

### C. Traversal & Doors (Guard Before Taking)
At every `index`, the Watchman tries two doors:
1. **Skip Door (Always Open):** Ignore `arr[index]` and move forward.  
   `int skip = helper(arr, index + 1, cap, memo);`
2. **Take Door (Guarded by `arr[index] <= cap`):** Only open this door if the item fits. Add `arr[index]` on the way back up!  
   `int take = 0;`  
   `if (arr[index] <= cap) {`  
   `    take = arr[index] + helper(arr, index + 1, cap - arr[index], memo);`  
   `}`

### D. Combine & Final Answer
* Inside `helper`: `return memo[index][cap] = Math.max(take, skip);`
* In the caller method:  
  `int best = helper(arr, 0, total / 2, memo);`  
  `return total - 2 * best;`

### E. Memoization Table Checklist
* **Dimensions:** `new int[n][cap + 1]` (because `index` ranges `0 .. n - 1` and `cap` ranges `0 .. total / 2`, inclusive).
* **No `offset` needed:** Because of the `arr[index] <= cap` guard, `cap` **never** becomes negative.
* **Sentinel value:** Fill with `-1` (safe because every valid sum returned by `helper` is $\ge 0$).

---

## 3. Visual Traversal Trace

Trace `arr = [1, 2, 7]`.  
* `total = 10`, so `cap = 10 / 2 = 5`.
* Start at `helper(0, 5)`:

```text
                        helper(0, cap=5)  [item=1]
                       /                          \
           Take 1 (+1)                              Skip 1 (+0)
           /                                                  \
     helper(1, cap=4) [item=2]                          helper(1, cap=5) [item=2]
        /              \                                    /              \
  Take 2 (+2)      Skip 2 (+0)                        Take 2 (+2)      Skip 2 (+0)
     /                    \                              /                    \
helper(2, cap=2)     helper(2, cap=4)              helper(2, cap=3)     helper(2, cap=5)
  [item=7 > 2]         [item=7 > 4]                  [item=7 > 3]         [item=7 > 5]
  (Take blocked)       (Take blocked)                (Take blocked)       (Take blocked)
      |                    |                             |                    |
  Skip -> 0            Skip -> 0                     Skip -> 0            Skip -> 0
```

Now read the answers bubbling **back up**:
* Leftmost leaf returns `0` $\rightarrow$ Take 2 adds `+2` (returns `2`) $\rightarrow$ Take 1 adds `+1` (returns `3`).
* Right side best is `2` (taking only `2`).
* Root returns `Math.max(3, 2) = 3`.
* Final answer: `total - 2 * best = 10 - 2 * 3 = 4` (Groups: `{1, 2} = 3` and `{7} = 7`).

---

## 4. Starter Worked Example (IDE-Ready Java Code)

### Problem: Equal-ish Cargo Loading
You have $N$ boxes with integer weights `weights[]`. Load every box onto either **Truck A** or **Truck B** so that the absolute weight difference between the two trucks is minimized. Return that minimum difference.

Paste this directly into your IDE (`Main.java`) and run it to verify everything works cleanly:

```java
import java.util.Arrays;

public class Main {

    private static int helper(int[] weights, int index, int cap, int[][] memo) {
        // Base case: no more boxes left OR bag is completely full
        if (index == weights.length || cap == 0) {
            return 0;
        }

        // Memo lookup
        if (memo[index][cap] != -1) {
            return memo[index][cap];
        }

        // Door 1: Skip current box
        int skip = helper(weights, index + 1, cap, memo);

        // Door 2: Take current box (only if it fits in remaining capacity)
        int take = 0;
        if (weights[index] <= cap) {
            take = weights[index] + helper(weights, index + 1, cap - weights[index], memo);
        }

        // Cache and return the maximum sum <= cap
        return memo[index][cap] = Math.max(take, skip);
    }

    public static int minTruckDifference(int[] weights) {
        int total = 0;
        for (int w : weights) {
            total += w;
        }

        int cap = total / 2;
        int[][] memo = new int[weights.length][cap + 1];
        for (int i = 0; i < weights.length; i++) {
            Arrays.fill(memo[i], -1);
        }

        int bestGroupOne = helper(weights, 0, cap, memo);
        return total - 2 * bestGroupOne;
    }

    public static void main(String[] args) {
        System.out.println("Test 1 (Expected 0):  " + minTruckDifference(new int[]{3, 1, 4, 2, 2}));
        System.out.println("Test 2 (Expected 0):  " + minTruckDifference(new int[]{1, 5, 11, 5}));
        System.out.println("Test 3 (Expected 4):  " + minTruckDifference(new int[]{1, 2, 7}));
        System.out.println("Test 4 (Expected 10): " + minTruckDifference(new int[]{10}));
    }
}
```

---

## 5. Original IDE Practice Set (Solve Locally — No Online Judge)

Create a new file or method in your IDE for each problem and test your code against every provided test case.

---

### EASY (4 Problems — Lock In Clean Layer 2 Execution)

#### Easy 1: Two-Basket Apple Split
You have $N$ apples with positive integer weights given in `int[] apples`. Every apple must be placed into either Basket A or Basket B. Return the **minimum possible absolute difference** between the total weights of the two baskets.

* **Constraints:** $1 \le N \le 40$, $1 \le \text{apples}[i] \le 100$
* **Test Cases:**
  1. `apples = {4, 7, 10}` $\rightarrow$ Expected: `1` *(Baskets: `{4, 7} = 11` and `{10} = 10`)*
  2. `apples = {2, 2, 2, 2, 2}` $\rightarrow$ Expected: `2` *(Baskets: `{2, 2, 2} = 6` and `{2, 2} = 4`)*
  3. `apples = {8, 3, 5}` $\rightarrow$ Expected: `0` *(Baskets: `{8}` and `{3, 5}`)*

---

#### Easy 2: Dual-Core CPU Task Balancer
A server has **2 identical CPU cores** that run in parallel. You are given $N$ independent tasks where `times[i]` is the execution time (in milliseconds) of task `i`. Every task must run on either Core 1 or Core 2. Return the **minimum possible total time** needed for **both** cores to finish all tasks (i.e., minimize $\max(\text{Core1Time}, \text{Core2Time})$).

* **Constraints:** $1 \le N \le 40$, $1 \le \text{times}[i] \le 200$
* **Test Cases:**
  1. `times = {4, 5, 6, 8}` $\rightarrow$ Expected: `12` *(Core 1: `{5, 6} = 11`, Core 2: `{4, 8} = 12`)*
  2. `times = {10, 2, 3, 4}` $\rightarrow$ Expected: `10` *(Core 1: `{2, 3, 4} = 9`, Core 2: `{10} = 10`)*
  3. `times = {7, 7, 7}` $\rightarrow$ Expected: `14` *(Core 1: `{7} = 7`, Core 2: `{7, 7} = 14`)*

---

#### Easy 3: Tug-of-War Team Totals
$N$ students with strength ratings `int[] strength` are splitting into Team Red and Team Blue (team sizes do **not** need to be equal) so that the strength difference between the two teams is as small as possible. Return an integer array `new int[]{smallerTeamSum, largerTeamSum}` showing the total strength of both teams in the optimal split.

* **Constraints:** $1 \le N \le 40$, $1 \le \text{strength}[i] \le 100$
* **Test Cases:**
  1. `strength = {6, 1, 3, 2, 5}` $\rightarrow$ Expected: `[8, 9]`
  2. `strength = {12, 3, 4}` $\rightarrow$ Expected: `[7, 12]`
  3. `strength = {5, 5, 10}` $\rightarrow$ Expected: `[10, 10]`

---

#### Easy 4: Battery Pack Polarity Offset
You have $N$ battery cells with voltages `int[] volts`. You wire all $N$ cells in series, and for each cell you must choose its orientation: either forward (`+volts[i]`) or reversed (`-volts[i]`). Return the **minimum possible non-negative net voltage** across the whole pack.

* **Constraints:** $1 \le N \le 40$, $1 \le \text{volts}[i] \le 150$
* **Test Cases:**
  1. `volts = {3, 4, 9}` $\rightarrow$ Expected: `2` *(`+9 - 4 - 3 = 2`)*
  2. `volts = {1, 1, 2, 3, 5}` $\rightarrow$ Expected: `0` *(`+5 + 1 - 3 - 2 - 1 = 0`)*
  3. `volts = {15, 2, 3}` $\rightarrow$ Expected: `10` *(`+15 - 3 - 2 = 10`)*

---

### MEDIUM (3 Problems — Train Layer 1 Unmasking)

#### Medium 1: Twin Elevators with Existing Loads
A skyscraper has Elevator A and Elevator B. Elevator A **already** carries a fixed load of `fixedA` kg, and Elevator B **already** carries a fixed load of `fixedB` kg. Now $N$ waiting crates with weights `int[] crates` must all be loaded onto either Elevator A or Elevator B. Return the **minimum possible absolute weight difference** between the two elevators after all crates are loaded.

* **Constraints:** $0 \le \text{fixedA}, \text{fixedB} \le 500$, $1 \le N \le 40$, $1 \le \text{crates}[i] \le 100$
* **Test Cases:**
  1. `fixedA = 10, fixedB = 4, crates = {3, 5}` $\rightarrow$ Expected: `2` *(Load both crates in B: A = 10, B = 12)*
  2. `fixedA = 20, fixedB = 5, crates = {4, 6, 7}` $\rightarrow$ Expected: `2` *(Load all crates in B: A = 20, B = 22)*
  3. `fixedA = 12, fixedB = 2, crates = {1, 2, 3}` $\rightarrow$ Expected: `4` *(Load all crates in B: A = 12, B = 8)*

---

#### Medium 2: Domino Flip Balance
You are given $N$ domino tiles represented by two arrays `int[] top` and `int[] bottom`, where tile `i` initially has `top[i]` on its top half and `bottom[i]` on its bottom half. For each tile, you may either leave it as-is or **flip it upside down** (swapping its top and bottom numbers). After choosing which tiles to flip, return the **minimum possible absolute difference** between the sum of all top halves and the sum of all bottom halves:

$$\left| \sum_{i=0}^{N-1} \text{top}[i] - \sum_{i=0}^{N-1} \text{bottom}[i] \right|$$

* **Constraints:** $1 \le N \le 40$, $1 \le \text{top}[i], \text{bottom}[i] \le 200$
* **Test Cases:**
  1. `top = {5, 2, 8}`, `bottom = {2, 6, 3}` $\rightarrow$ Expected: `2` *(Flip tile 1 and tile 2 $\rightarrow$ tops `{5, 6, 3} = 14`, bottoms `{2, 2, 8} = 12`)*
  2. `top = {10, 4, 7, 2}`, `bottom = {4, 7, 1, 5}` $\rightarrow$ Expected: `0`
  3. `top = {9, 1, 2}`, `bottom = {1, 2, 4}` $\rightarrow$ Expected: `5`

---

#### Medium 3: Server Load Shedding (One Emergency Cancel)
You have $N$ background jobs with memory footprints `int[] mem` and 2 identical servers. Every job must run on Server 1 or Server 2 — **except** you have an emergency override that allows you to **cancel at most 1 job** (meaning you may cancel 0 jobs or 1 job completely, and all remaining jobs must be split between the two servers). Return the **minimum possible absolute memory difference** between Server 1 and Server 2.

* **Constraints:** $1 \le N \le 35$, $1 \le \text{mem}[i] \le 100$
* **Test Cases:**
  1. `mem = {10, 3, 4}` $\rightarrow$ Expected: `1` *(Cancel `10`, split `{3}` and `{4}`)*
  2. `mem = {2, 5, 8, 3}` $\rightarrow$ Expected: `0` *(Cancel `2`, split `{8}` and `{5, 3}`)*
  3. `mem = {15}` $\rightarrow$ Expected: `0` *(Cancel `15`, both servers get `0`)*

---

### HARD (1 Problem — Stretch the Watchman Engine)

#### Hard 1: Balanced Roster with Exact Equal Headcount
A company has $N$ engineers (where **$N$ is guaranteed to be even**, $N = 2K$) with skill ratings `int[] skills`. You must divide them into **Team Alpha** and **Team Beta** such that:
1. Team Alpha has **exactly $K$ engineers** and Team Beta has **exactly $K$ engineers**.
2. The absolute difference between Team Alpha's total skill and Team Beta's total skill is **minimized**.

Return that minimum possible skill difference.

*(Warning: Plain Variant 5 without the headcount constraint will fail Test Cases 1 and 4! Think carefully about what new parameter your Watchman needs, and what happens to your base case when a path reaches `index == n` with the wrong headcount.)*

* **Constraints:** $2 \le N \le 30$ ($N$ is even), $1 \le \text{skills}[i] \le 100$
* **Test Cases:**
  1. `skills = {1, 2, 3, 10}` ($K = 2$) $\rightarrow$ Expected: `6` *(Teams `{2, 3} = 5` and `{1, 10} = 11`; note `{1, 2, 3}` vs `{10}` is illegal!)*
  2. `skills = {4, 9, 5, 6, 10, 2}` ($K = 3$) $\rightarrow$ Expected: `0` *(Teams `{2, 6, 10} = 18` and `{4, 5, 9} = 18`)*
  3. `skills = {1, 1, 1, 100}` ($K = 2$) $\rightarrow$ Expected: `99` *(Teams `{1, 1} = 2` and `{1, 100} = 101`)*
  4. `skills = {3, 4, 5, 10, 12, 14}` ($K = 3$) $\rightarrow$ Expected: `2` *(Teams `{14, 5, 4} = 23` and `{12, 10, 3} = 25`; note `{14, 10}` vs `{12, 5, 4, 3}` is illegal!)*