## Bubble Sort

## Optimized Bubble Sort

## Insertion Sort
`selected = Array[Index];

for (int i = 1; i <= Index; i++)
{
    Comparisons += 1;
    if (_selected < Array[Index - i])
        Array[Index - i + 1] = Array[Index - i];
    else
    {
        Array[Index - i + 1] = selected;
        break;
    }

    if (i == Index)
    {
        Array[Index - i] = selected;
        break;
    }
}`


## Selection Sort

## Quick Sort