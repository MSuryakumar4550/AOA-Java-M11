
# EX 1A – Print All Numbers

## DATE:
20/12/2026

## AIM:
To write a Java program that takes an integer input N from the user and prints all the numbers from 1 to N, separated by spaces, on a single line.

## Algorithm
1. Start the program.
2. Read an integer N from the user using the Scanner class.
3. Use a for loop starting from 1 up to N.
4. Print each number separated by a space.
5. Stop the program.

## Program:
```java
/*
Program to print all numbers from 1 to N
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        for (int i = 1; i <= n; i++) {
            System.out.print(i + " ");
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
5

Output:
1 2 3 4 5
```

## Result:
The program was successfully executed, and all the numbers from 1 to N were printed on a single line.
