## Testing setup

Tests were performed using my own implementation of the algorithms in Unity, with algorithms sorting the input data from smallest to largest.


### Algorithms tested
* [Bubble Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#bubble-sort)
* [Optimized Bubble Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#optimized-bubble-sort)
* [Insertion Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#insertion-sort)
* [Selection Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#selection-sort)
* [Quick Sort](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Algorithm-Pseudo%E2%80%90code-Implementation#quick-sort) (Adapted from: [Introduction to Algorithms](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/))

### Data Setup

Three different sizes of arrays filled with integers consisting of [twenty](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#20-element-comparisons-chart), a [hundred](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#100-element-comparisons-chart), and a [thousand](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#1000-element-comparisons-chart) elements.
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

Quick sort, despite its name, is not always the quickest. On small data sets it tends performs worse than other algorithms, at times even being beaten in comparison count by bubble sort. It performs better on larger array sizes, with both comparisons and writes staying comparatively low. However, it seems to have an issue with data that contains a lot of duplicate values, or is already in a sorted state.

## Time Testing

I was requested to add data regarding algorithm completion time to the testing results. I was hesitant to do so as it is influenced by a lot of other factors such as what machine it is running on currently and if any other processes are taking up resources during a test. I have done my best to minimize variances in the testing data, but due to lacking a dedicated machine to perform tests with some of the data might be skewed.
All algorithms were tested 5 times per data set, with the average value being compared in the charts.

First up: all algorithms were time tested on array sizes of [20](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#20-element-time-chart), [100](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#100-element-time-chart), and [250](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#250-element-time-chart) elements. An additional test on a [1111](https://github.com/Nine-Theta/AT-SortingAlgorithms/wiki/Charts#1111-element-time-chart) element array was run on insertion sort, selection sort, and quick sort.

The reason for the seemingly oddly numbered final test is due to the way the quicksort algorithm was implemented. As a result of this a limitation exists for the maximum number of elements in an array, being 1111. When the number of elements exceed this a stack overflow occurs as a result of how Unity handles recursion within coroutines.
Additionally, bubble sort and Optimized bubble sort have been removed from this final test for practical reasons, as the time required for even a single iteration of bubble sort takes over 10 minutes.

### Analysis
The thing that is immediately obvious from the charts is that both bubble sort and its "optimized" variant take a massive amount of time to sort an array, even on the smallest test size, compared to the other algorithms. The only exception being when the array is already sorted, where they even manage to outperform the competition at times.
Other than this, Selection sort seems to struggle at 20 elements, then outperforming all other at a 100 elements, before returning to more average performance at 250 elements, and finally being the slowest of the the three algorithms at 1111 elements.

For the 1111 element chart specifically an interesting thing that starts to happen is that quick sort starts to consistently outperform the other algorithms



