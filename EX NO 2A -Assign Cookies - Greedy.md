
# EX 2A Assign Cookies using Greedy Algorithm. 
## DATE: 9.12.26
## AIM:
To Write a Java program for the following Constraints.
Assume you are an awesome parent and want to give your children some cookies. But, you should give each child at most one cookie.

Each child i has a greed factor g[i], which is the minimum size of a cookie that the child will be content with; and each cookie j has a size s[j]. If s[j] >= g[i], we can assign the cookie j to the child i, and the child i will be content. Your goal is to maximise the number of your content children and output the maximum number.

## Algorithm
1. Start the program and read the number of children and their greed factors into array g.
2. Read the number of cookies and their sizes into array s.
3. Sort both arrays in ascending order.
4. Use two pointers to compare each child's greed factor with the cookie size. If the cookie size is greater than or equal to the greed factor, assign the cookie and increment the child pointer. Increment the cookie pointer in every iteration.
5. Return and display the maximum number of content children, then stop the program.   

## Program:
```
/*
Program to implement Reverse a String
Developed by: Sri Yaline R
Register Number: 212224040325

import java.util.*;

public class AssignCookies {
    
    public static int findContentChildren(int[] g, int[] s) {
        // Type Your Logic Here.
        Arrays.sort(g);
        Arrays.sort(s);
        int i=0,j=0;
        while(i<g.length && j<s.length)
        {
            if(s[j]>=g[i])
            i++;
            j++;
        }
        return i;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] g = new int[n];
        for (int i = 0; i < n; i++) g[i] = sc.nextInt();
        int m = sc.nextInt();
        int[] s = new int[m];
        for (int i = 0; i < m; i++) s[i] = sc.nextInt();
        System.out.println(findContentChildren(g, s));
    }
} 
*/
```

## Output:
<img width="383" height="462" alt="image" src="https://github.com/user-attachments/assets/b655d5cf-c79b-46d6-84f2-d857fdeaa07d" />



## Result:
The program successfully print all the numbers from 1 to N. 
