# Pandas-in-Machine-Learning
# Pandas Series Operations

This notebook provides an introduction to Pandas Series and demonstrates various operations, including creation from different data types and set-like operations (union, intersection, difference).

## Table of Contents

- [Introduction to Pandas Series](#introduction-to-pandas-series)
- [Creating Series from Various Data Types](#creating-series-from-various-data-types)
- [Series Item Access (iloc, loc)](#series-item-access-iloc-loc)
- [Series Set Operations](#series-set-operations)
  - [Items in Series A but not in Series B](#items-in-series-a-but-not-in-series-b)
  - [Intersection of Two Series](#intersection-of-two-series)
  - [Union of Two Series](#union-of-two-series)
  - [Items Not Common to Both Series](#items-not-common-to-both-series)

## Introduction to Pandas Series

A Pandas Series is a one-dimensional labeled array capable of holding any data type (integers, strings, floating point numbers, Python objects, etc.). The axis labels are collectively called the index.

```python
import pandas as pd

animals = ["Tiger","Bear","Moose"]
pd.Series(animals)
```

```
0    Tiger
1     Bear
2    Moose
dtype: object
```

## Creating Series from Various Data Types

Pandas Series can be created from lists, NumPy arrays, and dictionaries.

```python
pd.Series([1,2,3])

import numpy as np
np.array([3,4,5])
pd.Series(np.array([3,4,5]))

dict={'a':1,'b':2,'c':3}
pd.Series(dict)
```

```
a    1
b    2
c    3
dtype: int64
```

## Series Item Access (iloc, loc)

Items in a Series can be accessed by their integer position (`iloc`) or by their label (`loc`).

```python
sports={"Archery":"Bhutan","Golf":"Scotland","Sumo":"Japan","Taekwondo":"South Korea"}
s=pd.Series(sports)
s

s.iloc[2]
```

```
'Japan'
```

```python
s['Golf']
```

```
'Scotland'
```

## Series Set Operations

Demonstrations of common set operations between two Pandas Series.

### Items in Series A but not in Series B

```python
A=pd.Series([1,2,3,4,5])
B=pd.Series([3,4,5,6,7])
print(A)
print(B)
A[~A.isin(B)]
pd.Series(np.setdiff1d(A,B))
```

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
0    3
1    4
2    5
3    6
4    7
dtype: int64

0    1
1    2
dtype: int64
```

### Intersection of Two Series

```python
a=pd.Series([1,2,3,4,5])
b=pd.Series([3,4,5,6,7])
print(a)
print(b)
a[a.isin(b)]
```

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
0    3
1    4
2    5
3    6
4    7
dtype: int64
0    3
1    4
2    5
dtype: int64
```

### Union of Two Series

```python
a=pd.Series([1,2,3,4,5])
b=pd.Series([3,4,5,6,7])
print(a)
print(b)
pd.Series(np.union1d(a,b))
```

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
0    3
1    4
2    5
3    6
4    7
dtype: int64

0    1
1    2
2    3
3    4
4    5
5    6
6    7
dtype: int64
```

### Items Not Common to Both Series

This is also known as the symmetric difference.

```python
A=pd.Series([1,2,3,4,5])
B=pd.Series([3,4,5,6,7])
print(A)
print(B)
pd.Series(list(set(A)^set(B)))
```

```
0    1
1    2
2    3
3    4
4    5
dtype: int64
0    3
1    4
2    5
3    6
4    7
dtype: int64

0    1
1    2
2    6
3    7
dtype: int64
```
