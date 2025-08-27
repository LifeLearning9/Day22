# Day22 : Write an algorithm to determine if a number n is a happy number.
A happy number is a number defined by the following process:
Starting with any positive integer, replace the number by the sum of the squares of its digits.
Repeat the process until the number equals 1 (where it will stay), or it loops endlessly in a cycle that does not include 1.
Return true if n is a happy number, and false if not.

**TestCases**
1. Input: n = 19     ,Output: true
2. Input:n = 2        Output : false

**Intuition**
1. Every number eventually either reaches 1 (happy number) or falls into a cycle.
2. If a cycle forms, it will never reach 1.
3. We can use Floyd’s Cycle Detection Algorithm (fast and slow pointers) to detect loops efficiently without extra space.

**Algorithm Flow**
1.Define a helper function getNext(n) to compute the sum of squares of digits.
2. Use two pointers:
  slow → moves one step (getNext)
  fast → moves two steps (getNext(getNext))
3. Continue until:
  fast == 1 → return true (happy number found)
  slow == fast → return false (cycle detected)

**Complexity Analysis**
Time Complexity: O(log n) 
Space Complexity: O(1)
