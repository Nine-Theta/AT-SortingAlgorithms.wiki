## Bubble Sort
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