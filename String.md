Imagine your watchman's building stretched sideways into a 2×2 grid of toll rooms. Each room has a manager sitting inside with an entry fee, and every room has two doors: one going Right, and one going Down.
[ Manager (0,0): ₹2 ] ──right──▶ [ Manager (0,1): ₹5 ] ──right──▶ 🧱 BRICK WALL
         │                                │
        down                             down
         ▼                                ▼
[ Manager (1,0): ₹1 ] ──right──▶ [ Manager (1,1): ₹3 (EXIT) ]
         │
        down
         ▼
    🧱 BRICK WALL

In your 1D building story, every person only had to ask one neighbor (the floor above). Here, every manager has two doors—so they simply ask both neighbors before replying to you.
The Conversation (Minimum Path Sum)
You walk up to Manager (0,0) and ask: "What is the cheapest total fee to reach the EXIT from your room?"
 * Manager (0,0) (Fee: ₹2):
   "I don't know! Let me ask my Right neighbor first, then my Down neighbor. I'll pick whichever is cheaper, add my ₹2, and tell you."
   He opens the Right door and asks Manager (0,1).
 * Manager (0,1) (Fee: ₹5):
   "I don't know either! Let me check both of my doors."
   * He opens his Right door → slams into a Brick Wall. A sign on the wall says: "DEAD END — Penalty ₹1 Crore (INF)!" He writes down: right = INF.
   * He isn't done yet—he still has to check his Down door. He opens it and asks Manager (1,1).
 * Manager (1,1) (Fee: ₹3 — THE EXIT):
   "You're looking for the exit? I AM the exit! You don't need to open any more doors. Just pay my ₹3 and you're out."
   He hands ₹3 back up to Manager (0,1) and shuts the conversation immediately.
 * Back to Manager (0,1) (Fee: ₹5):
   He looks at his two notes: Right = INF (brick wall), Down = ₹3.
   Cheaper option is ₹3. He adds his own fee: ₹5 + ₹3 = ₹8.
   He turns to Manager (0,0): "From my room, the cheapest is ₹8."
 * Back to Manager (0,0) (Fee: ₹2):
   He writes down right = ₹8. Now he checks his Down door and asks Manager (1,0).
 * Manager (1,0) (Fee: ₹1):
   * Opens his Right door → asks Manager (1,1), who says again: "I'm the exit! Just ₹3." (right = 3).
   * Opens his Down door → hits a Brick Wall (down = INF).
   * Compares 3 vs INF → picks 3, adds his own fee (₹1 + ₹3 = ₹4), and tells Manager (0,0): "From my room, it's ₹4."
 * Finally, Manager (0,0) (Fee: ₹2):
   He has both answers: Right said ₹8, Down said ₹4.
   He picks the cheaper one (₹4), adds his own fee (₹2 + ₹4 = ₹6), and tells you: "Cheapest total is ₹6."
Why this single story explains every rule in 2D recursion
 * Why (1,1) doesn't get added twice: The Exit manager charges his ₹3 and stops (base case). Every other manager only adds their own fee after hearing back from their two doors.
 * Why the Brick Wall says INF instead of 0: Imagine if the Brick Wall yelled "₹0!" Manager (0,1) would compare ₹0 (wall) vs ₹3 (exit), think "Hey, walking into the brick wall is free!", and falsely report ₹5 + ₹0 = ₹5. Putting INF on the wall forces every manager to ignore it.
 * How the exact same story solves Unique Paths (#62): Keep the exact same rooms and managers, just change your question to "How many different routes reach the exit?"
   * Exit Manager (1,1) says: "You reached me! That's 1 route."
   * Brick Wall says: "You can't walk through bricks—0 routes."
   * Every other manager has no fee to add; they just add right + down and report the total.
 * What Memoization is in this story: Notice Manager (1,1) got bothered twice (once by (0,1) and once by (1,0)). In a 10×10 building, managers get asked thousands of times—so the first time a manager finishes calculating their answer, they stick a Post-it note on their forehead (memo[r][c]). Next time someone opens their door, they just point at the Post-it note without checking any doors.
Now whenever you read a new 2D grid problem, just put yourself inside one room as the manager and ask three things: Which doors do I have? What does the Exit manager say? What does the Brick Wall yell?
Does 2D recursion click with this story the same way the watchman building did?
