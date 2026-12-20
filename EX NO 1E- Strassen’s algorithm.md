
# EX 1E – Integer Multiplication using Divide and Conquer Approach (Strassen's Algorithm)

## DATE:
20/12/2026

## AIM:
To write a Java program to multiply two square matrices A and B of size n × n, where n is a power of 2, using Strassen's Matrix Multiplication algorithm. This algorithm reduces the number of recursive multiplications from 8 to 7 and achieves a time complexity of approximately O(n^2.81).

## Algorithm
1. Start the program and read the size n and elements of the two square matrices A and B.
2. Divide both matrices into four equal-sized submatrices: A11, A12, A21, A22 and B11, B12, B21, B22.
3. Calculate the seven products (M1 to M7) using Strassen's formulas recursively.
4. Combine the seven products to calculate the four submatrices of the resultant matrix C.
5. Display the resultant matrix and stop the program.

## Program:
```java
/*
Program to perform Matrix Multiplication
using Strassen's Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    static int[][] multiply(int[][] A, int[][] B, int n) {

        int[][] C = new int[n][n];

        if (n == 1) {
            C[0][0] = A[0][0] * B[0][0];
            return C;
        }

        int size = n / 2;

        int[][] A11 = new int[size][size];
        int[][] A12 = new int[size][size];
        int[][] A21 = new int[size][size];
        int[][] A22 = new int[size][size];

        int[][] B11 = new int[size][size];
        int[][] B12 = new int[size][size];
        int[][] B21 = new int[size][size];
        int[][] B22 = new int[size][size];

        split(A, A11, 0, 0);
        split(A, A12, 0, size);
        split(A, A21, size, 0);
        split(A, A22, size, size);

        split(B, B11, 0, 0);
        split(B, B12, 0, size);
        split(B, B21, size, 0);
        split(B, B22, size, size);

        int[][] M1 = multiply(add(A11, A22), add(B11, B22), size);
        int[][] M2 = multiply(add(A21, A22), B11, size);
        int[][] M3 = multiply(A11, subtract(B12, B22), size);
        int[][] M4 = multiply(A22, subtract(B21, B11), size);
        int[][] M5 = multiply(add(A11, A12), B22, size);
        int[][] M6 = multiply(subtract(A21, A11), add(B11, B12), size);
        int[][] M7 = multiply(subtract(A12, A22), add(B21, B22), size);

        int[][] C11 = add(subtract(add(M1, M4), M5), M7);
        int[][] C12 = add(M3, M5);
        int[][] C21 = add(M2, M4);
        int[][] C22 = add(subtract(add(M1, M3), M2), M6);

        combine(C, C11, 0, 0);
        combine(C, C12, 0, size);
        combine(C, C21, size, 0);
        combine(C, C22, size, size);

        return C;
    }

    static void split(int[][] P, int[][] Q, int row, int col) {
        for (int i = 0; i < Q.length; i++) {
            for (int j = 0; j < Q.length; j++) {
                Q[i][j] = P[i + row][j + col];
            }
        }
    }

    static void combine(int[][] P, int[][] Q, int row, int col) {
        for (int i = 0; i < Q.length; i++) {
            for (int j = 0; j < Q.length; j++) {
                P[i + row][j + col] = Q[i][j];
            }
        }
    }

    static int[][] add(int[][] A, int[][] B) {
        int n = A.length;
        int[][] C = new int[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                C[i][j] = A[i][j] + B[i][j];
            }
        }

        return C;
    }

    static int[][] subtract(int[][] A, int[][] B) {
        int n = A.length;
        int[][] C = new int[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                C[i][j] = A[i][j] - B[i][j];
            }
        }

        return C;
    }

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        if (n <= 0 || (n & (n - 1)) != 0) {
            System.out.println("Size must be a power of 2");
            sc.close();
            return;
        }

        int[][] A = new int[n][n];
        int[][] B = new int[n][n];

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                A[i][j] = sc.nextInt();
            }
        }

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                B[i][j] = sc.nextInt();
            }
        }

        int[][] C = multiply(A, B, n);

        System.out.println("Resultant Matrix:");

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < n; j++) {
                System.out.print(C[i][j] + " ");
            }
            System.out.println();
        }

        sc.close();
    }
}
```

## Output:

```text
Input:
2
1 2
3 4
5 6
7 8

Output:
Resultant Matrix:
19 22
43 50
```

## Result:
The Java program was successfully executed to multiply two square matrices using Strassen's Matrix Multiplication algorithm, and the expected output was verified.
