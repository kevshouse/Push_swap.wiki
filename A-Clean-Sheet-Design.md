Here's a consolidated markdown file with all components. You can download it here (replace URL with actual file host):

# Push Swap - 42 Project Architecture Guide

## Project Structure
```tree
push_swap/
├── includes/
│   ├── sorting_machine.h    # Public sorting interface
│   ├── stack_machine.h      # Public stack operations
│   └── stack_machine_internal.h # Private stack details
├── src/
│   ├── main.c               # Entry point
│   ├── stack_machine/
│   │   ├── operations/      # Operation implementations
│   │   ├── utils/           # Helper functions
│   │   └── init.c           # Stack initialization
│   └── sorting_machine/
│       ├── control.c        # Algorithm controller
│       └── algorithms/      # Sorting strategies
└── libft/   
              # Custom library
```  
### Core Architecture Diagram

```mermaid
graph TD
    A[main] -->|initializes| B[stack_machine]
    B -->|provides API| C[sorting_machine]
    C -->|uses operations| B
    D[stack_machine_internal] -.hidden.-> B
```


stack_machine.h

```c
#ifndef STACK_MACHINE_H
# define STACK_MACHINE_H

typedef struct s_machine t_machine;

// Initialization
t_machine*  stack_machine_init(int argc, char **argv);
void        stack_machine_free(t_machine *m);

// Stack Operations
void        sa(t_machine *m);
void        pb(t_machine *m);
void        ra(t_machine *m);
// ... all 11 operations

// State Inspection
int         stack_size(t_machine *m);
bool        stack_is_sorted(t_machine *m);

#endif

```
sorting_machine.h
```c
#ifndef SORTING_MACHINE_H
# define SORTING_MACHINE_H

# include "stack_machine.h"

// Public Sorting Interface
void        sorting_control(t_machine *m);

#endif
```
Main Program Structure
```c
#include "sorting_machine.h"

int main(int argc, char **argv) 
{
    t_machine *machine;
    
    if (argc < 2) return 0;
    
    machine = stack_machine_init(argc, argv);
    if (!machine) return 1;
    
    sorting_control(machine);
    stack_machine_print_ops(machine);
    stack_machine_free(machine);
    return 0;
}
```
Algorithm Selection Flow
Diagram
```mermaid
graph LR
    A[Input Size] --> B{Choose Algorithm}
    B -->|<=5| C[Hardcoded Sort]
    B -->|6-100| D[Hybrid Sort]
    B -->|\>100| E[Radix Sort]
    C --> F[Execute]
    D --> F
    E --> F

```
Makefile Template
```c
makefile

NAME = push_swap
SRC = src/main.c \
      src/stack_machine/*.c \
      src/sorting_machine/*.c
LIBFT = libft/libft.a

all: $(NAME)

$(NAME): $(SRC) $(LIBFT)
    cc -Wall -Wextra -Werror -Iincludes $^ -o $@

clean:
    make -C libft clean

fclean: clean
    rm -f $(NAME)

re: fclean all

.PHONY: all clean fclean re

```
**Key Features**
* Encapsulation
*     Strict visibility control between components
* Internal stack details hidden from sorting algorithms
*     Performance
* Radix sort for large datasets
*     Hybrid approach for medium sizes
* Optimal hardcoded solutions for small stacks
*     Error Handling

```c
void stack_machine_error(t_machine *m) {
    ft_putstr_fd("Error\n", STDERR_FILENO);
    stack_machine_free(m);
    exit(EXIT_FAILURE);
}

```
**Input Validation**
**Integer range checking**
**Duplicate detection**
**Proper quoted argument handling**

Benchmark Targets
Input Size	Operation Limit
100	<700 ops
500	<5500 ops

To use this template:
1. Create new files using the provided code blocks
2. Maintain strict header inclusion discipline
3. Implement algorithm-specific logic in sorting_machine/algorithms/
4. Add error checking to all stack operations

## This architecture ensures Norm compliance while providing an optimized solution that meets all project requirements.
Mermaid Diagram: Sorting Machine Architecture
```mermaid
classDiagram
    direction LR

    class SortingController {
        +control(t_machine *m)
        -decide_algorithm(size: int) Algorithm
    }

    class Algorithm {
        <<interface>>
        +execute(t_machine *m)
    }

    class SmallSort {
        +execute(t_machine *m)
        -sort_3()
        -sort_5()
    }

    class HybridSort {
        +execute(t_machine *m)
        -partition_chunks()
        -optimized_insertion()
    }

    class RadixSort {
        +execute(t_machine *m)
        -calculate_max_bits()
        -sort_by_bit(bit: int)
    }

    SortingController --> Algorithm : dispatches
    Algorithm <|-- SmallSort
    Algorithm <|-- HybridSort
    Algorithm <|-- RadixSort

    note for SortingController "Encapsulated switching logic\nExposed only through control()"
    note for Algorithm "Polymorphic interface\nHidden from main()"

```
** Key components:**

*    Public Interface (StackMachine):
*    Methods exposed to sorting machine
*    Handles initialization/cleanup
*    Provides stack operations and inspection
*    Internal Implementation (InternalStack):
*    Manages actual stack structures
*    Contains core operation logic
*    Never directly accessed externally

Data Structures:

* Stack: Manages nodes with size tracking
* Node: Basic doubly-linked list element

Helpers:

* Input validation/parsing
* Error handling utilities
* Memory management helpers


### Here's a Mermaid class diagram for the Stack Machine architecture and its interfaces:
```mermaid
classDiagram
    direction TB

    class StackMachine {
        <<Public Interface>>
        +init(argc, argv) StackMachine*
        +free(machine*)
        +sa()
        +sb()
        +pa()
        +pb()
        +ra()
        +rb()
        +rra()
        +rrb()
        +get_top_a() int
        +get_size_a() int
        +is_sorted() bool
    }

    class InternalStack {
        <<Internal Implementation>>
        -Stack a
        -Stack b
        -t_node* create_node(int value)
        -void stack_rotate(Stack* s)
        -void stack_rev_rotate(Stack* s)
        -void stack_swap(Stack* s)
        -void stack_push(Stack* src, Stack* dst)
    }

    class Stack {
        <<Internal Structure>>
        -top: Node*
        -bottom: Node*
        -size: int
        +add_front(int value)
        +add_back(int value)
        +clear()
    }

    class Node {
        <<Internal Structure>>
        -value: int
        -prev: Node*
        -next: Node*
    }

    note for StackMachine "Public API exposed to sorting machine\nMaintains state through InternalStack"
    note for InternalStack "Hidden implementation details\nContains actual stack operations"
    note for Stack "Doubly-linked list container\nNever exposed externally"
    note for Node "Basic stack element\nOnly manipulated through Stack methods"

    StackMachine --> InternalStack : contains
    InternalStack --> Stack : manages
    Stack --> Node : contains
    InternalStack ..> Stack : uses operations
    InternalStack ..> Node : creates/destroys

    class Helpers {
        <<Internal Utilities>>
        +validate_input()
        +parse_args()
        +is_duplicate()
        +handle_error()
    }

    InternalStack ..> Helpers : uses

```

**Visibility Flow**

```mermaid
graph LR
    A[Sorting Machine] -->|Only accesses| B[StackMachine Public API]
    B -->|Manages| C[InternalStack]
    C -->|Uses| D[Helpers]
    C -->|Contains| E[Stack/Node Structures]
    style B stroke:#green,stroke-width:2px
    style C stroke:#red,stroke-dasharray:5 5
    style E stroke:#red,stroke-dasharray:5 5
```
### *    Key components:

* Public Interface (StackMachine):
* Methods exposed to sorting machine
* Handles initialization/cleanup
* Provides stack operations and inspection
* Internal Implementation (InternalStack):
* Manages actual stack structures
* Contains core operation logic

**Never directly accessed externally**

### Data Structures:

* Stack: Manages nodes with size tracking
* Node: Basic doubly-linked list element

### Helpers:

* Input validation/parsing
* Error handling utilities
* Memory management helpers

    **This architecture ensures:**

1. Strict separation between public interface and internal implementation
1. Complete encapsulation of stack data structures
1. Clear boundaries for Norm compliance
1. Safe error handling through utility layer
1. Modular components for easy maintenance

***
```bash
project/
├── includes/
│   ├── ft_bool.h
│   ├── stack_machine.h
│   ├── stack_machine_internal.h
│   └── sorting_machine.h
├── src/
│   ├── stack_machine/
│   │   ├── operations/
│   │   │   ├── push.c
│   │   │   ├── swap.c
│   │   │   └── rotate.c
│   │   └── initialization.c
│   ├── sorting_machine/
│   │   ├── control.c
│   │   └── algorithms/
│   └── main.c
└── libft/
    └── ...
```
a norm-compliant header structure for your push_swap project with custom boolean handling and proper encapsulation:

1. ft_bool.h (Project-wide Boolean)
```c
#ifndef FT_BOOL_H
# define FT_BOOL_H

typedef enum e_bool {
    FT_FALSE,
    FT_TRUE
} t_bool;

#endif
```
2. stack_machine.h (Public Interface)
```c
#ifndef STACK_MACHINE_H
# define STACK_MACHINE_H

# include "ft_bool.h"

typedef struct s_machine t_machine;

// Initialization/Cleanup
t_machine  *stack_machine_init(int argc, char **argv);
void        stack_machine_free(t_machine *m);

// Core Operations
void        sa(t_machine *m);
void        sb(t_machine *m);
void        pa(t_machine *m);
void        pb(t_machine *m);
void        ra(t_machine *m);
void        rb(t_machine *m);
void        rr(t_machine *m);
void        rra(t_machine *m);
void        rrb(t_machine *m);
void        rrr(t_machine *m);

// Stack Inspection
t_bool      stack_is_sorted(t_machine *m);
int         stack_size_a(t_machine *m);
int         stack_size_b(t_machine *m);

#endif
3. stack_machine_internal.h (Private Implementation)
c
#ifndef STACK_MACHINE_INTERNAL_H
# define STACK_MACHINE_INTERNAL_H

# include "ft_bool.h"

typedef struct s_node {
    int             value;
    struct s_node   *prev;
    struct s_node   *next;
} t_node;

typedef struct s_stack {
    t_node          *top;
    t_node          *bottom;
    int             size;
} t_stack;

struct s_machine {
    t_stack         a;
    t_stack         b;
    t_bool          error_state;
};

// Internal Helpers
t_bool      validate_input(char **args);
t_node      *create_node(int value);
void        stack_add_front(t_stack *s, t_node *new);
void        stack_clear(t_stack *s);

#endif
```
4. sorting_machine.h (Algorithm Interface)
```c
#ifndef SORTING_MACHINE_H
# define SORTING_MACHINE_H

# include "stack_machine.h"

void        sorting_control(t_machine *m);

#endif
```
5. main.c Usage Example
```c
#include "sorting_machine.h"

int main(int argc, char **argv)
{
    t_machine *machine;

    if (argc < 2)
        return (0);
    machine = stack_machine_init(argc, argv);
    if (!machine)
        return (1);
    sorting_control(machine);
    stack_machine_free(machine);
    return (0);
}
```
### Key Architecture Features:

#### Encapsulation Layers

```mermaid

graph TD
    A[main.c] -->|uses| B[sorting_machine.h]
    B -->|depends on| C[stack_machine.h]
    C -->|internal details| D[stack_machine_internal.h]
   
```
#### Type Safety
* All stack operations use t_machine opaque pointer
* Internal node structure hidden from sorting algorithms
* Custom boolean type prevents conflicts

Error Handling

```c
// In stack_machine_internal.h
struct s_machine {
    ...
    t_bool          error_state; // FT_TRUE if error occurs
};

// Usage in implementation
if (invalid_condition) {
    m->error_state = FT_TRUE;
    return;
}
```
Norm Compliance

All headers have proper guards
Typedefs use t_ prefix
No forbidden functions/headers
Functions under 25 lines
```bash
File Structure
project/
├── includes/
│   ├── ft_bool.h
│   ├── stack_machine.h
│   ├── stack_machine_internal.h
│   └── sorting_machine.h
├── src/
│   ├── stack_machine/
│   │   ├── operations/
│   │   │   ├── push.c
│   │   │   ├── swap.c
│   │   │   └── rotate.c
│   │   └── initialization.c
│   ├── sorting_machine/
│   │   ├── control.c
│   │   └── algorithms/
│   └── main.c
└── libft/
    └── ...
```
_**This architecture ensures strict separation of concerns while maintaining 42's coding standards. The sorting algorithms only interact with the stack through the public interface, and internal stack details remain completely hidden.**_
