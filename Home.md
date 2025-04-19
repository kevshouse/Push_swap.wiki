# Welcome to the Push_swap wiki!
To tackle the Push_swap project effectively, I'll follow a structured approach based on the divide and conquer strategy. Here's a clear plan to implement a simple yet efficient solution:

# Approach: Divide and Conquer with Merge Strategy
## Problem Analysis:

The goal is to sort stack A using the minimum number of operations.
Operations include push, swap, and rotate commands.
Algorithm Selection:

Use a divide and conquer approach, splitting the stack into smaller chunks, sorting each, and merging them.
For small stacks (e.g., ≤5 elements), use a brute-force or simple sorting method.
For larger stacks, recursively split and sort.
Implementation Strategy:

a. Divide:

Split the stack into two halves.
Recursively sort each half.
b. Merge:

Use a temporary stack (B) to merge sorted halves.
Compare top elements of both halves and push the smaller one to stack B.
Once merged, push elements back to stack A.
Optimization:

Minimize rotations by efficiently choosing pivot points and calculating the cost of each move.
Use an array to store and sort elements, then determine the optimal order for pushing to stack B.
Code Structure:

Write functions for handling small stacks, splitting, sorting, and merging.
Ensure clean and modular code for ease of debugging and maintenance.
Testing:

Test with various input sizes and edge cases.
Validate each function separately before integration.
Solution Code Outline
```c

#include <stdio.h>
#include <stdlib.h>

// Structure to represent stacks
typedef struct   s_stack
{
    int         *items;
    int         size;
    int         capacity;
}               t_stack;

// Function prototypes
void            swap(t_stack *stack);
void            push(t_stack *from, t_stack *to);
void            rotate(t_stack *stack);
void            reverse_rotate(t_stack *stack);
void            sort_small_stack(t_stack *a, t_stack *b);
void            sort_stack(t_stack *a, t_stack *b);
void            merge(t_stack *a, t_stack *b);

int             find_pivot(t_stack *stack);
void            split_stack(t_stack *a, t_stack *b, int pivot);

int             main(int argc, char **argv)
{
    // Initialize stacks A and B
    t_stack      a;
    t_stack      b = {NULL, 0, 0};

    // Read input and populate stack A
    // ... (code to read input and initialize stack A)

    sort_stack(&a, &b);
    return (0);
}

void            sort_stack(t_stack *a, t_stack *b)
{
    if (a->size <= 5)
    {
        sort_small_stack(a, b);
        return;
    }

    int          pivot = find_pivot(a);
    t_stack      left;
    t_stack      right;

    split_stack(a, b, pivot);
    sort_stack(&left, b);
    sort_stack(&right, b);
    merge(&left, &right, a);
}

void            merge(t_stack *left, t_stack *right, t_stack *a)
{
    while (left->size > 0 && right->size > 0)
    {
        if (left->items[0] <= right->items[0])
            push(left, a);
        else
            push(right, a);
    }
    while (left->size > 0)
        push(left, a);
    while (right->size > 0)
        push(right, a);
}

int             find_pivot(t_stack *stack)
{
    // Implement logic to find a suitable pivot, e.g., median
}

void            split_stack(t_stack *a, t_stack *b, int pivot)
{
    // Implement logic to split stack A into two halves around the pivot
}

void            sort_small_stack(t_stack *a, t_stack *b)
{
    // Implement brute-force sorting for small stacks
}

void            push(t_stack *from, t_stack *to)
{
    // Implement push operation
}

void            swap(t_stack *stack)
{
    // Implement swap operation
}

void            rotate(t_stack *stack)
{
    // Implement rotate operation
}

void            reverse_rotate(t_stack *stack)
{
    // Implement reverse rotate operation
}
```
# Explanation
* Divide and Conquer: 
The stack is recursively split into smaller chunks until each chunk is small enough to be sorted with a simple method.
* Merge Strategy: 
  * Sorted chunks are merged back together by comparing elements and using stack B as temporary storage.
* Optimization: 
  * The choice of pivot and efficient merging minimizes the number of operations, ensuring an optimal solution.
* Code Structure: 
  * Modular functions handle different aspects of the algorithm, making the code easier to understand and maintain.
By following this plan, I can develop an efficient and effective solution to the Push_swap project, ensuring minimal moves and correct sorting of the stack.