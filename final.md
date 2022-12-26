# 期末專案
## LeetCode 17. Letter Combinations of a Phone Number https://leetcode.com/problems/letter-combinations-of-a-phone-number/description/
### After I used ChatGPT to generate it, I understood it, and after modifying the format, I submitted it

Given a string containing digits from 2-9 inclusive, return all possible letter combinations that the number could represent. Return the answer in any order.

A mapping of digits to letters (just like on the telephone buttons) is given below. Note that 1 does not map to any letters.

**Example 1:**

> Input: digits = "23"
> Output: ["ad","ae","af","bd","be","bf","cd","ce","cf"]

**Example 2:**

> Input: digits = ""
> Output: []

**Example 3:**

> Input: digits = "2"
> Output: ["a","b","c"]
 

**Constraints:**

* 0 <= digits.length <= 4
* digits[i] is a digit in the range ['2', '9'].

**Answer**

You can define a helper function that takes in the current combination being built and the remaining digits to be processed.

For each digit, you can retrieve the corresponding letters from the mapping and append each letter to the current combination. Then, you can call the helper function with the updated combination and the remaining digits to be processed.

Here is some sample code in Python that demonstrates this approach:

>     def letterCombinations(digits: str) -> List[str]:
>     if not digits:
>         return []
>     mapping = {
>         "2": "abc",
>         "3": "def",
>         "4": "ghi",
>         "5": "jkl",
>         "6": "mno",
>         "7": "pqrs",
>         "8": "tuv",
>         "9": "wxyz"
>     }
>     # Initialize the result list with the first digit's letters
>     result = list(mapping[digits[0]])
>     # Recursively build the combinations
>     for ch in digits[1:]:
>         temp = []
>         for letter in mapping[ch]:
>             for comb in result:
>                 temp.append(comb + letter)
>         result = temp
>     return result

This solution has a time complexity of O(4^n), where n is the number of digits, because for each digit there are at most 4 possible letters and the helper function is called recursively for each combination. The space complexity is O(4^n) as well, because the result list stores all the combinations.

**after modified**

>     def letterCombinations(self, digits):
>         """
>         :type digits: str
>         :rtype: List[str]
>         """
>         if not digits:
>             return []
>         mapping = {
>                     '2':['a','b','c'],
>                     '3':['d','e','f'],
>                     '4':['g','h','i'],
>                     '5':['j','k','l'],
>                     '6':['m','n','o'],
>                     '7':['p','q','r','s'],
>                     '8':['t','u','v'],
>                     '9':['w','x','y','z']
>                   }
>         all_solns = []
>         self.letter_combinations([], 0, digits, all_solns, mapping)
>         return all_solns
>     
>     def letter_combinations(self, so_far, k, digits, all_solns, mapping):
>         if k == len(digits):
>             all_solns.append("".join(so_far))
>         else:
>             for c in mapping[digits[k]]:
>                 so_far.append(c)
>                 self.letter_combinations(so_far, k+1, digits, all_solns, mapping)
>                 so_far.pop()
>         return