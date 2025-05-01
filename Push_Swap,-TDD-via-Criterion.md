# Test-Driven Development Approach for Push_Swap Data Loading

1. Test Cases for Stack Initialization

    ### Objective: Verify stack is correctly initialized.
* Test Cases:
* test_stack_init: Check that top, second_last, tail are NULL and size is 0 after initialization.
* Implied Function/s:``` void init_stack(t_stack *stack); // Adds to header```
2. Test Cases for Input Parsing

    ### Objective: Validate conversion of CLI arguments to stack elements.
Test Cases:
Valid Input:
test_parse_valid_numbers: Input "3" "1" "2" → Stack a has size 3, top=3, tail=2.
test_parse_single_element: Input "42" → Stack size=1, top=42, is_sorted=true.
Invalid Input:
test_parse_non_integer: Input "5a" → Error triggered.
test_parse_overflow: Input "2147483648" → Error triggered.
### Implied Functions:
```c
bool parse_arguments(int argc, char **argv, t_stack *a); // Adds to header
int   ft_atoi_secure(const char *str, bool *error);      // Not in header yet
```
3. Test Cases for Duplicate Detection

    ### Objective: Ensure no duplicate values in the stack.
### Test Cases:
test_duplicate_detection: Input "1" "2" "1" → Error triggered, stack remains empty.
Implied Functions:
c
Run
Copy code
bool has_duplicates(t_stack *a); // Adds to header
4. Test Cases for Edge Cases

    ### Objective: Handle empty input and pre-sorted data.
Test Cases:
test_empty_input: No arguments → Error/graceful handling (depends on project specs).
test_already_sorted: Input "1" "2" "3" → is_sorted returns true.
Implied Logic:
Update is_sorted to handle empty stacks safely.
5. Test Cases for Stack Operations

    ### Objective: Validate push and helper functions.
Test Cases:
test_push_single_element: Push 5 → Verify top=5, tail=5, size=1.
test_push_multiple_elements: Push 3 → 1 → 2 → Verify order 3 → 1 → 2.
Implied Functions:
Ensure push updates second_last and tail correctly (already declared but needs implementation).
Example Test Suite Structure (Criterion)

```c

#include <criterion/criterion.h>
#include "push_swap.h"

// Test: Stack Initialization
Test(stack_init, basic) {
    t_stack a;
    init_stack(&a);
    cr_assert_null(a.top);
    cr_assert_null(a.tail);
    cr_assert_eq(a.size, 0);
}

// Test: Valid Input Parsing
Test(parsing, valid_input) {
    t_stack a;
    init_stack(&a);
    char *argv[] = {"./push_swap", "3", "1", "2"};
    bool success = parse_arguments(4, argv, &a);
    
    cr_assert(success);
    cr_assert_eq(a.size, 3);
    cr_assert_eq(a.top->data, 3);
    cr_assert_eq(a.tail->data, 2);
    free_stack(&a); // Implied cleanup function
}

// Test: Duplicate Detection
Test(parsing, duplicates) {
    t_stack a;
    init_stack(&a);
    char *argv[] = {"./push_swap", "1", "1"};
    bool success = parse_arguments(3, argv, &a);
    
    cr_assert_not(success);
    cr_assert_eq(a.size, 0);
}
```
### Required Header Additions

```c

// Add these to push_swap.h
void        init_stack(t_stack *stack);
bool        parse_arguments(int argc, char **argv, t_stack *a);
bool        has_duplicates(t_stack *a);
void        free_stack(t_stack *stack); 
int         ft_atoi_secure(const char *str, bool *error); // Private in .c file
```
### Next Steps

*     Implement failing tests → observe compilation errors.
*     Gradually implement functions to pass tests.
*     Extend tests for Turksort once data loading is validated.