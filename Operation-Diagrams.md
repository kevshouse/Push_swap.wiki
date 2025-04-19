## Below are the Mermaid diagrams representing the two stacks (A and B) and the various operation functions used in the Push_swap project.

1. Stack Representation
```mermaid
graph TD
    A[Stack A] -->|Contains| A1[5]
    A -->|Contains| A2[3]
    A -->|Contains| A3[1]
    A -->|Contains| A4[4]
    A -->|Contains| A5[2]

    B[Stack B] -->|Empty| B1[ ]
```
2. Operation Functions
a. Push Operation

```mermaid
graph TD
    A[Stack A] -->|pb push b| A1[5]
    A -->|pb| A2[3]
    A -->|pb| A3[1]
    A -->|pb| A4[4]
    A -->|pb| A5[2]

    B[Stack B] -->|After pb| B1[2]
    B -->|After pb| B2[ ]

```
b. Swap Operation
```mermaid
graph TD
    A[Stack A] -->|sa swap a| A1[5]
    A -->|sa| A2[3]
    A -->|sa| A3[1]
    A -->|sa| A4[4]
    A -->|sa| A5[2]

    A -->|After sa| A1[3]
    A -->|After sa| A2[5]
    A -->|After sa| A3[1]
    A -->|After sa| A4[4]
    A -->|After sa| A5[2]
```
c. Rotate Operation

```mermaid
graph TD
    A[Stack A] -->|ra rotate a| A1[5]
    A -->|ra| A2[3]
    A -->|ra| A3[1]
    A -->|ra| A4[4]
    A -->|ra| A5[2]

    A -->|After ra| A1[3]
    A -->|After ra| A2[1]
    A -->|After ra| A3[4]
    A -->|After ra| A4[2]
    A -->|After ra| A5[5]
```
d. Reverse Rotate Operation

```mermaid
graph TD
    A[Stack A] -->|rra reverse rotate a| A1[5]
    A -->|rra| A2[3]
    A -->|rra| A3[1]
    A -->|rra| A4[4]
    A -->|rra| A5[2]

    A -->|After rra| A1[2]
    A -->|After rra| A2[5]
    A -->|After rra| A3[3]
    A -->|After rra| A4[1]
    A -->|After rra| A5[4]
```
## Summary of Diagrams
*** Stack Representation:** Shows the initial state of stacks A and B.
* **Push Operation:** Illustrates how an element is pushed from stack A to stack B.
* **Swap Operation:** Demonstrates how the top two elements of stack A are swapped.
* **Rotate Operation:** Displays how the elements of stack A are rotated upwards.
* **Reverse Rotate Operation:** Shows how the elements of stack A are rotated downwards.

These diagrams provide a clear visual representation of the stacks and the operations performed on them in the Push_swap project.


Bookmark message
Copy message
Export

