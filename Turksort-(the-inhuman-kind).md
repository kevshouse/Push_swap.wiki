# The Turksort algorithm is a hybrid sorting approach optimized for the push_swap problem, which involves sorting a list using two stacks with specific operations.
## Here's a step-by-step explanation of how it works:

### Initial Sorting Phase (ft_turksort):

While list a has more than 3 elements,
1. the algorithm repeatedly identifies the smallest element and calculates the most efficient way to move it to list b.
1. For each element, it determines the optimal path (either rotating up or down) to bring it to the top of its current list, minimizing the number of operations.
1. Once the element is at the top, it is pushed to list b.
1. Final Adjustment (ft_turksort_back):

After reducing list a to 3 or fewer elements,
1. these are sorted directly.
1. The algorithm then moves elements from b back to a in a sorted manner, again using the most efficient paths to minimize operations.
1. Efficient Element Movement (ft_bringtotop and Helper Functions):

These functions adjust the positions of elements in both stacks by rotating them together or individually to align the target element for the next push or pull operation.
The algorithm considers whether moving up or down is more efficient based on the element's position relative to the middle of the list.
### Optimal Path Calculation:
The algorithm calculates the cost (number of operations) to move elements and chooses the path with the least cost, ensuring efficiency.
By combining these strategies, Turksort efficiently sorts the list with minimal operations, making it well-suited for the constraints of the push_swap problem.