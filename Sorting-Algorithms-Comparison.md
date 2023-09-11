## Description

When working with any kind of digital data, a common need is for it to be organized in some manner. Sorting an array of items is often a requirement for other algorithms to work efficiently, and for humans to work with it effectively.

The output of any proper sorting algorithm has to satisfy the following requirements:
1. None of the elements are smaller or larger (depending on the order) than the previous element in the list.
2. The elements contained are identical to the input. Only their order is to have changed, not the elements themselves.

### Evaluation Proposal

Implement several sorting algorithms in a Unity project, and compare how the different algorithms perform when handling varying input of integer data.

## Testing setup

Tests were performed using my own implementation of the algorithms in Unity, with algorithms sorting the input data from smallest to largest.


### Algorithms tested
* [Bubble Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#bubble-sort)
* [Optimized Bubble Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#optimized-bubble-sort)
* [Insertion Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#insertion-sort)
* [Selection Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#selection-sort)
* [Quick Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#quick-sort) (Adapted from: [Introduction to Algorithms](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/))

### Data Setup

Three different sizes of arrays filled with integers consisting of twenty, a hundred, and a thousand elements.
There were nine different variants for an array to be organized in,
with the algorithms being tested against each other on every variant per array size.

### Array Variants:

* **Inverted** – Array filled with descending sequential numbers in range n .. 1.

* **Pyramid** – Array filled with ascending every sequential even number starting at 0, until reaching n-1, then descending by every sequential odd number until 1.

* **Random Order** – Array filled with every number in range 1 .. n, then randomized through Fisher-Yates shuffle. Random is seeded with 0.

* **Stair x** – Array filled by ascending numbers in steps of x size, until reaching the closest number to n, then starting over from 0 again. Using algorithm of  ([i] = (i % (ArrayLength / x +1)) * x).

* **Half-n-Half** – Array filled interchangeably by 0 & n.

* **All Elements 0** – Every element is 0.

* **Random Values** – Array filled by random values in Range 0 .. 100.

* **Sorted** – Array is already sorted.

## Results

The algorithms are compared on two statistics,
1. The amount of comparisons it makes between values
2. The amount of times it writes data to the array

I specifically did not compare completion time as this data would be influenced too much by the machine being tested on, the accuracy of the algorithm implementation, and on Unity's own performance.

### Analysis

By analyzing the data it quickly becomes clear bubble sort performs the worst in almost every scenario, and only becoming worse with larger data sets. The only case in which bubble sort wins out (regardless of input size) is when the data is already sorted.

Optimized bubble sort performs only slightly better, beating bubble sort in the number of comparisons made.

Insertion sort generally performs better than bubble sort in every metric, averaging about half the amount of writes and comparisons of optimized bubble. In a worst-case scenario of an inverted array however, its comparisons effectively equal optimized bubble. It also still writes to an array even when the array is already ordered.

Selection sort has a constant comparison count depending on the array size, with the amount being equal to (n^2 +n)/2. Its writes count is very low, however, with it never exceeding 2n in size.

Quick sort, despite its name, is not always the quickest. On small data sets it tends performs worse than other algorithms, at times even being beaten in comparison count by bubble sort. It performs well on larger array sizes, however, with both comparisons and writes staying comparatively low, unless it has to work with data that contains a lot of duplicate values, or is already sorted.

![image](https://github.com/Nine-Theta/AT-SortingAlgorithms/assets/54443865/23b0ca3d-8803-4242-88a5-7f0607dca189)
![image](https://github.com/Nine-Theta/AT-SortingAlgorithms/assets/54443865/d0a914f5-311f-4918-af15-d3509714f892)

