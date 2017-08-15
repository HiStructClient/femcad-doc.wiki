## Enumerable Range
Generates a sequence of integral numbers within a specified range

> <pre>array := Fcs.Converters.EnumerableRange(6)
gives
> <pre> [0,1,2,3,4,5]

It can also generate a sequence of strings like
> <pre>array := Fcs.Converters.EnumerableRange(3).Select( j => True)
which gives
> <pre> [True,True,True]
