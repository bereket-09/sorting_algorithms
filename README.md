# sorting_algorithms

**Classic sorting algorithms implemented in C, with their Big O time complexities. ALX Software Engineering programme project "Sorting Algorithms & Big O".**

## What it does

Each task is one sorting function declared in `sort.h`. Array-based sorts take `(int *array, size_t size)`; the linked-list sorts work on a doubly linked `listint_t` list. The sorts print the array (or list) at each step, as the project requires. Most tasks also have a `N-O` file that records its time complexity, one line each for best, average and worst case.

## Tasks

| Task | Source | Algorithm |
| --- | --- | --- |
| 0 | `0-bubble_sort.c` | Bubble sort |
| 1 | `1-insertion_sort_list.c` | Insertion sort (doubly linked list) |
| 2 | `2-selection_sort.c` | Selection sort |
| 3 | `3-quick_sort.c` | Quick sort |
| 100 | `100-shell_sort.c` | Shell sort |
| 101 | `101-cocktail_sort_list.c` | Cocktail shaker sort (doubly linked list) |
| 102 | `102-counting_sort.c` | Counting sort |
| 103 | `103-merge_sort.c` | Merge sort |
| 104 | `104-heap_sort.c` | Heap sort |
| 105 | `105-radix_sort.c` | Radix sort |
| 106 | `106-bitonic_sort.c` | Bitonic sort |
| 107 | `107-quick_sort_hoare.c` | Quick sort (Hoare partition scheme) |
| 1000 | `1000-sort_deck.c` | Sorts a deck of cards (`deck.h`) |

Other files: `sort.h` (prototypes and the `listint_t` type), `print.c` (helpers that print arrays and lists), `N-main.c` (test drivers), and `notes`, `bitonic.py` and a few scratch files used while developing.

## Compile and run

Compile a task with its test driver and the print helpers:

```sh
gcc -Wall -Wextra -Werror -pedantic 0-main.c 0-bubble_sort.c print.c -o bubble
./bubble
```

The same pattern works for the other tasks, for example `103-main.c 103-merge_sort.c print.c`. Task 1000 uses `deck.h` instead of `sort.h`.

## Author

Bereket Zelalem
