
# EX 1C – Valid Pairs using Brute Force Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to find the number of valid pairs in a given integer array nums, where i < j and the absolute difference between nums[i] and nums[j] is equal to the given integer k.

## Algorithm
1. Start the program.
2. Read the size of the array, its elements, and the integer k.
3. Initialize a variable count to 0.
4. Use two nested for loops to check every possible pair (i, j), where i < j. If the absolute difference between the two elements is equal to k, increment count.
5. Print the count of valid pairs and stop the program.

## Program:
```java
/*
Program to find Valid Pairs using Brute Force Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        int k = sc.nextInt();
        int count = 0;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (Math.abs(nums[i] - nums[j]) == k) {
                    count++;
                }
            }
        }

        System.out.println(count);

        sc.close();
    }
}
```

## Output:

```text
Input:
4
3 2 1 5
2

Output:
3
```

## Result:
The Java program was successfully executed to find the number of valid pairs using the brute force approach, and the expected output was verified.
