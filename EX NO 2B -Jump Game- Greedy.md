
# EX 2B Jump Game using Greedy Algorithm.
## DATE: 10.12.26
## AIM:
To write a Java program to for given constraints.
You are given an array of integers. Each number represents the maximum number of steps you can jump forward from that position.

You start from the first element (index 0). 
Write a program to find the minimum number of jumps required to reach the last index of the array.

If it is not possible to reach the end, return -1.
## Algorithm
1. Start the program and read the size n and elements of the array nums.
2. If the array contains zero or one element, return 0 jumps.
3. Initialize jumps = 0, end = 0, and max = 0 to track the number of jumps and the maximum reachable index.
4. Traverse the array and update the maximum reachable index. Whenever the current index reaches end, increment the jump count and update end. If the last index is unreachable, return -1.
5. Display the minimum number of jumps required to reach the last index and stop the program.  

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R 
Register Number: 212224040325 
*/



import java.util.Scanner;

public class MinJumpToEnd {

    public static int minimumJumps(int[] nums) {

        int n = nums.length;

        if (n <= 1) {
            return 0;
        }

        int jumps = 0;
        int end = 0;
        int max = 0;

        for (int i = 0; i < n - 1; i++) {

            max = Math.max(max, i + nums[i]);

            if (i == end) {

                if (max == end) {
                    return -1;
                }

                jumps++;
                end = max;

                if (end >= n - 1) {
                    return jumps;
                }
            }
        }

        return -1;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        System.out.println("Minimum jumps to reach last index: " + minimumJumps(nums));
    }
}


```

## Output:
<img width="951" height="416" alt="image" src="https://github.com/user-attachments/assets/4ccec736-acb1-4db6-a5fb-af75705f3f0a" />



## Result:
The program successfully implemented and the expected output is verified.
