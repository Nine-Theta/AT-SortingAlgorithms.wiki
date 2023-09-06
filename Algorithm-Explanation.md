## Bubble Sort

## Optimized Bubble Sort

## Insertion Sort


foreach (Index in Array)
{
    selected = Array[Index];

    for (i = 1; i <= Index; i++)
    {
        if (selected < Array[Index - i])
        {
            Array[Index - i + 1] = Array[Index - i];
        }
        else
        {
            Array[pIndex - i + 1] = selected;
            break;
        }

        if (i == Index)
        {
            Array[Index - i] = selected;
            break;
        }
    }
}

## Selection Sort

## Quick Sort