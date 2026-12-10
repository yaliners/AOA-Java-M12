
# EX 2E Pattern Matching using KMP Algorithm.
## DATE: 10.12.26
## AIM:
To write a Java program for the following constraints.
Longest Palindromic Substring
Given a string s, return the longest palindromic substring in s.
using Manacher's Algorithm

## Algorithm
1. Start the program and read a string s.
2. Initialize an empty string result to store the longest palindrome.
3. Traverse each character and expand around its center to check both odd-length and even-length palindromes.
4. If a longer palindrome is found, update result with that substring.
5. Return and display the longest palindromic substring, then stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R 
Register Number: 212224040325 
*/


import java.util.Scanner;

public class Solution {

    public String longestPalindrome(String s) {
        if (s == null || s.length() <= 1) {
            return s;
        }

        String result = "";

        for (int i = 0; i < s.length(); i++) {

            // Odd length palindrome
            int left = i, right = i;

            while (left >= 0 && right < s.length() &&
                   s.charAt(left) == s.charAt(right)) {
                left--;
                right++;
            }

            if (right - left - 1 > result.length()) {
                result = s.substring(left + 1, right);
            }

            // Even length palindrome
            left = i;
            right = i + 1;

            while (left >= 0 && right < s.length() &&
                   s.charAt(left) == s.charAt(right)) {
                left--;
                right++;
            }

            if (right - left - 1 > result.length()) {
                result = s.substring(left + 1, right);
            }
        }

        return result;
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String input = scanner.nextLine();

        Solution sol = new Solution();
        String result = sol.longestPalindrome(input);

        System.out.println("Longest Palindromic Substring: " + result);

        scanner.close();
    }
}

```

## Output:

<img width="834" height="231" alt="image" src="https://github.com/user-attachments/assets/06338c17-6ff1-4d87-8043-973e8328e9e1" />


## Result:
The program successfully implemented and the expected output is verified.
