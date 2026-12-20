
# EX 1B – Power of 2

## DATE:
20/12/2026

## AIM:
To write a Java program to check whether a given integer n is a power of two. Return true if it is a power of two; otherwise, return false.

An integer n is a power of two if there exists an integer x such that n = 2^x.

## Algorithm
1. Start the program.
2. Read an integer n from the user.
3. Check whether n is greater than 0.
4. Use the condition `(n & (n - 1)) == 0` to check whether n is a power of two.
5. Print true if the condition is satisfied; otherwise, print false. Stop the program.

## Program:
```java
/*
Program to check whether a number is a Power of 2
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        if (n > 0 && (n & (n - 1)) == 0) {
            System.out.println("true");
        } else {
            System.out.println("false");
        }

        sc.close();
    }
}
```

## Output:

```text
Input:
16

Output:
true
```

```text
Input:
10

Output:
false
```

## Result:
The Java program was successfully executed to check whether the given integer is a power of two, and the expected output was verified.
