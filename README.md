# Number Pattern Generator using Loops
26GE005 Problem Solving Using C - Mini Project

A menu-driven C program that prints five number patterns (right triangle, inverted triangle, pyramid, Floyd's triangle, Pascal's triangle) for 1 to 9 rows, with input validation.

## Compile and run
    gcc pattern.c -o pattern
    ./pattern          (Windows: pattern.exe)

## Source code (pattern.c)
```c
/*
 * Number Pattern Generator using Loops
 * 26GE005 Problem Solving Using C - Mini Project
 */
#include <stdio.h>
#include <stdlib.h>

#define MIN_ROWS 1
#define MAX_ROWS 9   /* one digit per number keeps the shapes aligned */

/* Print n blank spaces */
void printSpaces(int n)
{
    int i;
    for (i = 0; i < n; i++)
        printf(" ");
}

/* 1, 12, 123, ... */
void rightTriangle(int rows)
{
    int i, j;
    for (i = 1; i <= rows; i++) {
        for (j = 1; j <= i; j++)
            printf("%d", j);
        printf("\n");
    }
}

/* Longest row first */
void invertedTriangle(int rows)
{
    int i, j;
    for (i = rows; i >= 1; i--) {
        for (j = 1; j <= i; j++)
            printf("%d", j);
        printf("\n");
    }
}

/* 1, 121, 12321, ... centred */
void pyramid(int rows)
{
    int i, j;
    for (i = 1; i <= rows; i++) {
        printSpaces(rows - i);
        for (j = 1; j <= i; j++)        /* rising part */
            printf("%d", j);
        for (j = i - 1; j >= 1; j--)    /* falling part */
            printf("%d", j);
        printf("\n");
    }
}

/* Consecutive numbers arranged as a triangle */
void floydTriangle(int rows)
{
    int i, j, num = 1;
    for (i = 1; i <= rows; i++) {
        for (j = 1; j <= i; j++)
            printf("%3d", num++);
        printf("\n");
    }
}

/* Each entry is built from the previous one in the same row */
void pascalTriangle(int rows)
{
    int i, j, value;
    for (i = 0; i < rows; i++) {
        printSpaces((rows - i - 1) * 2);
        value = 1;
        for (j = 0; j <= i; j++) {
            printf("%4d", value);
            value = value * (i - j) / (j + 1);
        }
        printf("\n");
    }
}

/* Read an integer in [low, high]; ask again on wrong input */
int readInt(const char *prompt, int low, int high)
{
    int value, ch, status;
    while (1) {
        printf("%s", prompt);
        status = scanf("%d", &value);
        if (status == EOF)
            exit(0);
        while ((ch = getchar()) != '\n' && ch != EOF)
            ;                            /* discard rest of line */
        if (status == 1 && value >= low && value <= high)
            return value;
        printf("Invalid input. Enter a number from %d to %d.\n", low, high);
    }
}

void showMenu(void)
{
    printf("\n===== NUMBER PATTERN GENERATOR =====\n");
    printf("1. Right Triangle\n");
    printf("2. Inverted Triangle\n");
    printf("3. Number Pyramid\n");
    printf("4. Floyd's Triangle\n");
    printf("5. Pascal's Triangle\n");
    printf("0. Exit\n");
}

int main(void)
{
    int choice, rows;

    do {
        showMenu();
        choice = readInt("Enter your choice: ", 0, 5);
        if (choice == 0)
            break;
        rows = readInt("Enter number of rows (1-9): ", MIN_ROWS, MAX_ROWS);
        printf("\n");
        switch (choice) {
        case 1: rightTriangle(rows);    break;
        case 2: invertedTriangle(rows); break;
        case 3: pyramid(rows);          break;
        case 4: floydTriangle(rows);    break;
        case 5: pascalTriangle(rows);   break;
        }
    } while (choice != 0);

    printf("Thank you!\n");
    return 0;
}
```

## Output screenshots
![1](screenshots/output1.png)
![2](screenshots/output2.png)
![3](screenshots/output3.png)

## Team members
1. Anish N S - 7376261ME108
2. Snegan S - 7376261ME200
