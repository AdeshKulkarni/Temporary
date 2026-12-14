Take a tiny 4-letter string s = "abca" and try filling the DP table by hand with int first. Watching where your pen stops is the fastest way to catch a bad DP type and discover the right one.
Step 1: Try int on s = "abca" and Watch Your Pen Stop
Start with the obvious guess: int dp[i][j] = number of palindromes inside s[i..j].
Fill the table from bottom to top, stopping right before the top-right cell dp[0][3] ("abca"):
| i \ j | 0 ('a') | 1 ('b') | 2 ('c') | 3 ('a') |
|---|---|---|---|---|
| 0 ('a') | 1 ("a") | 2 ("a","b") | 3 ("a","b","c") | ??? ("abca") |
| 1 ('b') | — | 1 ("b") | 2 ("b","c") | 3 ("b","c","a") |
| 2 ('c') | — | — | 1 ("c") | 2 ("c","a") |
| 3 ('a') | — | — | — | 1 ("a") |
Now put your finger on dp[0][3] ("abca") and try to compute it using only the numbers already in the table (imagine you are not allowed to re-read the middle of the string):
 * Check the outer letters: s[0] is 'a' and s[3] is 'a'. They match!
 * Now you must decide: "Does the whole string "abca" count as +1 new palindrome?"
 * Look down-left at your inner child dp[1][2]. The cell only holds the number 2.
Your pen stops here. That 2 only tells you "there are 2 palindromes somewhere inside s[1..2]." It does not tell you whether s[1..2] as a whole is a palindrome.
(Notice a second red flag you already hit earlier at dp[0][2]: to combine dp[0][1] = 2 and dp[1][2] = 2, both contain "b", so you had to subtract dp[1][1] (2 + 2 - 1 = 3). Whenever you have to subtract overlapping children, int count is fighting the problem.)
Step 2: How to Confirm int Is Truly Broken (The "Same Number" Test)
Before throwing int away, verify that no clever math formula can save it. Ask:
> "Can two different inner strings produce the exact same int in the child cell, while requiring opposite decisions (+1 vs +0) in the parent cell?"
> 
Test two 5-letter strings where s[0] == s[4] == 'a':
| String s | Inner s[1..3] | Palindromes inside s[1..3] | What int dp[1][3] stores | Should dp[0][4] add +1? |
|---|---|---|---|---|
| "abcba" | "bcb" | "b", "c", "b", "bcb" | 4 | YES (+1) — "abcba" is a palindrome |
| "aabba" | "abb" | "a", "b", "b", "bb" | 4 | NO (+0) — "aabba" is NOT a palindrome |
Both strings hand the exact same number 4 to the parent cell dp[0][4], yet one needs +1 and the other needs +0.
This is your proof: int destroys the exact information the parent needs. No if statement on the number 4 can ever separate "bcb" from "abb".
Step 3: How the Failure Tells You Which Type to Store Instead
You do not have to guess the replacement type. Read back the exact question where your pen got stuck in Step 1:
> The Stuck Question: "Is the entire inner substring s[i+1..j-1] a palindrome?"
> 
Look at the answer to your Stuck Question:
 * Is the answer a number/length/cost? No.
 * Is the answer Yes / No? Yes \rightarrow store boolean!
Use this 3-row mapping on any future DP problem—the answer to your Stuck Question automatically chooses the table's type:
| What the parent cell gets stuck asking the child cell | Type to put in dp[...] |
|---|---|
| "Is the child valid / a palindrome / matchable?" (Yes / No) | boolean |
| "What is the longest length / minimum cost ending at or inside the child?" (Best score) | int (using max / min) |
| "How many non-overlapping ways finish the child?" (Disjoint count) | int (using +) |
Step 4: Redraw the Same 4 × 4 Table for s = "abca" With boolean
Now change dp[i][j] to boolean ("Is s[i..j] itself a palindrome?") and keep a separate int count = 0 outside the table.
| i \ j | 0 ('a') | 1 ('b') | 2 ('c') | 3 ('a') |
|---|---|---|---|---|
| 0 ('a') | T ("a") | F ("ab") | F ("abc") | F ("abca") |
| 1 ('b') | — | T ("b") | F ("bc") | F ("bca") |
| 2 ('c') | — | — | T ("c") | F ("ca") |
| 3 ('a') | — | — | — | T ("a") |
Stand at dp[0][3] ("abca") again:
 * s[0] == s[3] ('a' == 'a') \rightarrow outer letters match.
 * Look down-left at dp[1][2] \rightarrow it says F (false).
 * Decision in O(1): true && false = F. Your pen never hesitates.
 * Count every T cell as you fill it \rightarrow count = 4.
And on our 5-letter test from Step 2:
 * "abcba" looks at dp[1][3] ("bcb") \rightarrow sees T \rightarrow dp[0][4] becomes T (count++).
 * "aabba" looks at dp[1][3] ("abb") \rightarrow sees F \rightarrow dp[0][4] becomes F.
Your repeatable 30-second routine for any new problem:
 * Draw a 4 × 4 table with the obvious type (usually the return type).
 * Fill it until you reach a parent cell that depends on a child cell.
 * Ask: "If I cover the string and ONLY look at the child cell's value, can I fill the parent?"
 * If no, write down the exact question you wish the child answered—its answer format (Yes/No, best score, or disjoint count) is the exact type your table must store.
Want to test this 4-step routine right now on Word Break (#139) or Longest Common Substring (#718) to see if you can catch the table definition yourself?
