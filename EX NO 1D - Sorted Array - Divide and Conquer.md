
# EX 1D – Sorted Array using Divide and Conquer Approach

## DATE:
20/12/2026

## AIM:
To write a Java program to find the median of two sorted arrays nums1 and nums2 of sizes m and n respectively, using the Divide and Conquer approach. The overall time complexity should be O(log(m+n)).

## Algorithm
1. Start the program and read the sizes and elements of the two sorted arrays.
2. Ensure that the first array is smaller than or equal to the second array.
3. Apply binary search on the first array to find the correct partition between the two arrays.
4. Check the maximum elements on the left side and minimum elements on the right side. If the partition is correct, calculate the median based on the total number of elements.
5. Print the median and stop the program.

## Program:
```java
/*
Program to find Median of Two Sorted Arrays
using Divide and Conquer Approach
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static double findMedian(int[] nums1, int[] nums2) {

        if (nums1.length > nums2.length) {
            return findMedian(nums2, nums1);
        }

        int m = nums1.length;
        int n = nums2.length;

        int low = 0, high = m;

        while (low <= high) {

            int partition1 = (low + high) / 2;
            int partition2 = (m + n + 1) / 2 - partition1;

            int maxLeft1 = (partition1 == 0)
                    ? Integer.MIN_VALUE : nums1[partition1 - 1];

            int minRight1 = (partition1 == m)
                    ? Integer.MAX_VALUE : nums1[partition1];

            int maxLeft2 = (partition2 == 0)
                    ? Integer.MIN_VALUE : nums2[partition2 - 1];

            int minRight2 = (partition2 == n)
                    ? Integer.MAX_VALUE : nums2[partition2];

            if (maxLeft1 <= minRight2 &&
                maxLeft2 <= minRight1) {

                if ((m + n) % 2 == 0) {
                    return (Math.max(maxLeft1, maxLeft2)
                          + Math.min(minRight1, minRight2)) / 2.0;
                } else {
                    return Math.max(maxLeft1, maxLeft2);
                }

            } else if (maxLeft1 > minRight2) {
                high = partition1 - 1;
            } else {
                low = partition1 + 1;
            }
        }

        return 0.0;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int m = sc.nextInt();
        int[] nums1 = new int[m];

        for (int i = 0; i < m; i++) {
            nums1[i] = sc.nextInt();
        }

        int n = sc.nextInt();
        int[] nums2 = new int[n];

        for (int i = 0; i < n; i++) {
            nums2[i] = sc.nextInt();
        }

        System.out.println(findMedian(nums1, nums2));

        sc.close();
    }
}
```

## Output:
```text
Input:
2
1 3
2
2 4

Output:
2.5
```

## Result:
The Java program was successfully executed to find the median of two sorted arrays using the Divide and Conquer approach, and the expected output was verified.
