 # Arrays: The Contigous Foundation

- Single unbroken block of contigous memory

- When you declare an array, the system allocates a fixewd amount of memory for it, which is determined by the size of the array and the type of elements it holds

- The variable representing the array doesn't hold all the data, it just holds the address of the first element in the array, which is called a pointer.

## Big O Performance Profile

1. Access/ Read: O(1) - Accessing any element in the array is constant time because you can directly calculate the memory address of any element using its index.

2. Insertion/ Deletion: O(N) Linear Time
  - Contiguous nature becomes bottleneck
  - Case: Insert new element at the beginning of the array
    - Must move all existing elements one position to the right to make space for the new element, resulting in O(N) time complexity.
  - Conclusion: Memory shifting makes insertions and deletions expensive
