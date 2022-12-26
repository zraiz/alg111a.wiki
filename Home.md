# 期中專案
## LeetCode 44. Wildcard Matching https://leetcode.com/problems/wildcard-matching/description/
### I submitted it directly after generating it with ChatGPT, I understood it, but did not modify it

Given an input string (s) and a pattern (p), implement wildcard pattern matching with support for '?' and '*' where:

* '?' Matches any single character.
* '*' Matches any sequence of characters (including the empty sequence).

The matching should cover the entire input string (not partial).

**Example 1:**

> Input: s = "aa", p = "a"
> Output: false
> Explanation: "a" does not match the entire string "aa".

**Example 2:**

> Input: s = "aa", p = "*"
> Output: true
> Explanation: '*' matches any sequence.

**Example 3:**

> Input: s = "cb", p = "?a"
> Output: false
> Explanation: '?' matches 'c', but the second letter is 'a', which does not match 'b'.
 

**Constraints:**

* 0 <= s.length, p.length <= 2000
* s contains only lowercase English letters.
* p contains only lowercase English letters, '?' or '*'.

**Answer**

>     def match(s: str, p: str) -> bool:
>     # Edge case: if pattern is empty, string must also be empty
>     if not p:
>         return not s
>     
>     # Initialize two pointers, i and j, to track the current position in s and p
>     i, j = 0, 0
>     # Initialize two variables, star and ss, to track the position of the last '*' character in p and the corresponding
>     # position in s
>     star, ss = -1, 0
>     
>     while i < len(s):
>         # If the current characters in s and p match, or p[j] is a '?' character, move both pointers forward
>         if j < len(p) and (s[i] == p[j] or p[j] == '?'):
>             i += 1
>             j += 1
>         # If p[j] is a '*' character, set star and ss to the current positions of j and i and move j forward
>         elif j < len(p) and p[j] == '*':
>             star = j
>             j += 1
>             ss = i
>         # If none of the above conditions are met, check if we have previously encountered a '*' character. If we have,
>         # set i to the next position after ss and set j to the position after star. If we have not encountered a '*'
>         # character, return False.
>         else:
>             if star != -1:
>                 j = star + 1
>                 ss += 1
>                 i = ss
>             else:
>                 return False
>     
>     # At the end of the loop, check if there are any remaining characters in p. If there are, they must all be '*'
>     # characters, so check if they are. If they are not, return False.
>     while j < len(p) and p[j] == '*':
>         j += 1
>     return j == len(p)

This function uses two pointers to iterate through s and p, and a while loop to check for matching characters. It also uses two additional variables, star and ss, to track the position of the last '*' character in p and the corresponding position in s.

To use this function, you can simply call it with a string and a pattern as arguments, like this:

Copy code

> result = match(s, p)

If the string s matches the pattern p, the function will return True. Otherwise, it will return False.

I hope this helps! Let me know if you have any questions or if you'd like to see an example of how to use the function.

