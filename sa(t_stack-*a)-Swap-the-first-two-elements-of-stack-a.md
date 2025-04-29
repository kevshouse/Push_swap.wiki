# `sa(t_stack *a)` Swap the first two elements of stack 'a'

Let's break down the sa (swap a) function step by step:

Purpose
Swaps the first two elements at the top of stack a. For example:

Before: [3, 1, 4] → After: [1, 3, 4]
If the stack has fewer than 2 elements, it does nothing.
Code Explanation
```c

void sa(t_stack *a)
{
    if (a->top && a->top->next)
    { // Check if there are at least 2 nodes
        t_node *first = a->top;   // Save the first node (e.g., value 3)
        t_node *second = first->next; // Save the second node (e.g., value 1)

        // Re-link the nodes
        first->next = second->next; // First node now points to third node (or NULL)
        second->next = first;       // Second node now points to first node
        a->top = second;            // Update stack's top to point to the new first node (second)
    }
}
```
Step-by-Step Visualization
Suppose stack a is [3, 1, 4] (where 3 is the top):

Before Swap:
```bash
a->top → 3 → 1 → 4 → NULL
```
After sa:
```bash
a->top → 1 → 3 → 4 → NULL
```
Key Details
Check Validity:
```c
if (a->top && a->top->next) ensures there are at least two nodes to swap.
If the stack is empty (a->top == NULL) or has only one node (a->top->next == NULL), the function exits early.
```
Pointer Rearrangement:

first and second are temporary pointers to the first and second nodes.

1. ```first->next = second->next```: The first node now skips the second node and points to the third node (or NULL if there are only two nodes).
2. ```second->next = first```: The second node now points back to the first node, completing the swap.
3. `a->top = second`: The stack's top pointer is updated to point to the new first node (originally the second node).
### Edge Cases
 * Empty Stack: Does nothing.
*  Single Element: Does nothing.
*  Two Elements: Swaps them (e.g., [5, 2] → [2, 5]).
*  Three+ Elements: Swaps the first two, leaving the rest unchanged.
### Why This Works
By re-linking the next pointers of the first two nodes, the function effectively swaps their positions in constant time (O(1)), making it very efficient. This is a fundamental operation for sorting algorithms like those used in the push_swap project.
### However! This code is not D.R.Y. or Modular.
The above shows code that manipulates stack 'a' only. Presumably we have to wright it all again if we need to manipulate a 'b' stack, etc.