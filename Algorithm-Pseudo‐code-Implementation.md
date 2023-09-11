## Bubble Sort

Bubble sort works by checking an element in the array against the next element, and swapping them if needed.
It then checks the next element (which can be the previous element if it swapped them before) against the following, and continues in this manner until it reaches the end of the array upon which it returns to the first element for another pass through the data.
It recognizes that the array is sorted if it makes no swaps during a pass.

    foreach(Index in Array)
    {
        if (Array[Index] > Array[Index + 1])
        {
            Swap(Index, Index + 1);
            madeChange = true;
        }
        if (Index > Length - 2)
        {
            if (!madeChange)
                break;
        Index = 0;
        madeChange = false;
    }

## Optimized Bubble Sort

Optimized bubble sort is identical to regular bubble sort, except it recognizes when an  element has been swapped to the end of the array. 
If an element has reached the end of the sorting range, it is in the proper position, so it can be skipped for further checks to improve efficiency.

    foreach(Index in Array)
    {
        if (Array[Index] > Array[Index + 1])
        {
            Swap(Index, Index + 1);
            madechange = true;

            if (Index + 1 == maxLength)
                maxLength--;
        }
        if (Index > maxLength - 1)
        {
            if (!madeChange)
                break;
            Index = 0;
            madeChange = false;
        }
    }

## Insertion Sort

For every index, insertion sort selects that element, and looks backwards through every element with a lower index than it. For each of those indices it sets their element to the index above it, until it finds a value that is equal or higher to the selected element, it then sets the element to that higher index.

    foreach(Index in Array)
    {
        selected = Array[Index];

        for (i = 1; i <= Index; i++)
        {
            if (selected < Array[Index - i])
                Array[Index - i + 1] = Array[Index - i];
            else
            {
                Array[Index - i + 1] = selected;
                break;
            }

            if (i == Index)
            {
                Array[Index - i] = _selected;
                break;
            }
        }
        if (Index >= Length - 1)
            break;
    }

## Selection Sort

For every index, selection sort looks through every higher index for the element with the lowest value and swaps that with the current element.

    foreach(Index in Array)
    {
        indexLowest = Index;

        for (int i = 0; i + Index < Length; i++)
        {
            if (Array[i + Index] < Array[indexLowest])
                indexLowest = i + Index;
        }

        if (indexLowest != Index)
            Swap(Index, indexLowest);

        if (Index >= Length - 1)
            break;
    }

## Quick Sort

Quick sort is a recursive algorithm, it selects a pivot value, and then sorts the array into two sections, one with every value lower than the pivot and the other higher than it. It then does the same thing again for every section, and subsequent subsections, until a subsection only contains one or two values, which in the latter case will be checked against each other and swapped if necessary.


    iLow = 0;
    iHigh = Length - 1;

    Sort()
    {
        high = iHigh;

        if (iLow >= 0 & iHigh >= 0 & iLow < iHigh)
        {
            pivot = Array[((iHigh - iLow) / 2) + iLow];
            int i = iLow - 1;
            int j = iHigh + 1;

            while (true)
            {
                do { i = i + 1; Comparisons++; } while (Array[i] < pivot);
                do { j = j - 1; Comparisons++; } while (Array[j] > pivot);

                if (i >= j)
                {
                    Index = j;
                    break;
                }
                else
                    Swap(i, j);
            }
            newPivot = Index;
            iHigh = newPivot;
            Sort();
            iLow = newPivot + 1;
            iHigh = high;
            Sort();
        }
    }