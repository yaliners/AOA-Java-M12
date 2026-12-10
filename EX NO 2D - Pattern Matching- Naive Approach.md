
# EX 2D Pattern Matching using Naive Approach.
## DATE: 10.12.26
## AIM:
To write a Java program to for given constraints.
Given text string with length n and a pattern with length m, the task is to prints all occurrences of pattern in text.
Note: You may assume that n > m.

Examples: 

Input:  text = "THIS IS A TEST TEXT", pattern = "TEST"
Output: Pattern found at index 10

Input:  text =  "AABAACAADAABAABA", pattern = "AABA"
Output: Pattern found at index 0, Pattern found at index 9, Pattern found at index 12
## Algorithm
1. Start the program and read the text string and pattern string from the user.
2. Calculate the lengths of the text (n) and pattern (m).
3. Traverse the text from index 0 to n-m using a loop.
4. Compare the pattern with the corresponding substring of the text character by character. If all characters match, print the starting index where the pattern is found.
5. Continue until all possible positions are checked, then stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R 
Register Number: 212224040325 
*/


import java.util.Scanner;

public class NaivePatternSearch {

    public static void search(String text, String pattern) {
        int n = text.length();
        int m = pattern.length();

        for (int i = 0; i <= n - m; i++) {
            int j;

            for (j = 0; j < m; j++) {
                if (text.charAt(i + j) != pattern.charAt(j)) {
                    break;
                }
            }

            if (j == m) {
                System.out.println("Pattern found at index " + i);
            }
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        String text = scanner.nextLine();
        String pattern = scanner.nextLine();

        search(text, pattern);

        scanner.close();
    }
}

```

## Output:
<img width="772" height="292" alt="image" src="https://github.com/user-attachments/assets/b7fc7497-8520-4f1e-b8cb-daa6ca695db5" />



## Result:
The program successfully implemented and the expected output is verified.
