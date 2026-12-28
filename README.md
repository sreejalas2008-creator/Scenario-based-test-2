# SCENARIO-BASED TEST 2

## Project Title: Weekly Temperature Analysis Using C

### 1. Problem Statement

Write a C program to accept temperatures recorded over a week and find the highest and lowest temperatures.

### 2. Objective

To develop a C program using arrays, loops and conditional statements to calculate the highest and lowest temperatures of a week.

### 3. Programming Language

C Programming

### 4. Algorithm

1. Start the program.
2. Declare an array to store temperatures for seven days.
3. Read the temperatures from the user.
4. Initialize the highest and lowest values with the first day's temperature.
5. Compare the remaining six temperatures.
6. Update the highest value if a greater temperature is found.
7. Update the lowest value if a smaller temperature is found.
8. Display the highest and lowest temperatures.
9. Stop the program.

### 5. Source Code

```c
#include <stdio.h>

int main()
{
    float temp[7], highest, lowest;
    int i;

    printf("Enter temperatures for 7 days:\n");

    for (i = 0; i < 7; i++)
    {
        printf("Day %d: ", i + 1);
        scanf("%f", &temp[i]);
    }

    highest = lowest = temp[0];

    for (i = 1; i < 7; i++)
    {
        if (temp[i] > highest)
        {
            highest = temp[i];
        }

        if (temp[i] < lowest)
        {
            lowest = temp[i];
        }
    }

    printf("\nHighest temperature = %.2f", highest);
    printf("\nLowest temperature = %.2f\n", lowest);

    return 0;
}
```

### 6. Sample Input

```text
Day 1: 30
Day 2: 31
Day 3: 29
Day 4: 32
Day 5: 28
Day 6: 33
Day 7: 30
```

### 7. Sample Output

```text
Highest temperature = 33.00
Lowest temperature = 28.00
```

### 8. Concepts Used

- Arrays
- For loops
- If statements
- Float data type
- User input and output

### 9. Conclusion

This program successfully calculates the highest and lowest temperatures recorded over seven days using arrays, loops and conditional statements in C.

### 10. Author

Student Assignment Submission
