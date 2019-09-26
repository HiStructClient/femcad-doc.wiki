## List of functions
1.  [Select](#map-expression-to-array-items)
2.  [Select Iterate](#Select-iterate)
3.  [SelectMany](#Select-many)
4.  [SelectManyFn](#SelectManyFn)
5.  [Max](#get-maximal-value), [MaxBy](#get-array-item-with-maximal-value) and [IndexOfMax](#get-index-of-maximal-value)
6.  [Min](#get-minimal-value), [MinBy](#get-array-item-with-minimal-value) and [IndexOfMin](#get-index-of-minimal-value)
7.  Order by [one column](#by-one-column) or [more columns](#by-more-columns)
8.  [Where](#filter-desired-values-out)
9.  [Find](#find-first-occurrence-of-desired-value)
10. [Take and Skip](#take-and-skip)
11. [Aggregate](#aggregate-value)
12. [AggregateIterate](#Aggregate-iterate)
13. [Zip](#combine-arrays-zip)
14. [ColectBy](#group-by-same-values-collect-buckets)
15. [Sum, SumItems](#summation) and [CumulativeSums](#cumulative-summation)
16. [All](#all-of-items-meets-the-condition) and [Any](#any-of-items-meets-the-condition)
17. [Array properties](#array-properties)
18. [Array operations](#array-operations)
19. [Array merging](#array-merging)
20. [Array multiplication](#array-multiplication)
21. [Spacings](#spacings)
22. [Array item replacement](#replacement)
23. [Other](#other)


## Map expression to array items
> <pre><i>array</i>.<b>Select(</b> item => exp. : <u>any</u> <b>)</b> : <u>array of any</u></pre>

## Select iterate

Allows using also index of every iteration.

#### Example:
     [1,1,2,1].SelectIterate(index,x => [index, x].ToString())
     ["[0, 1]", "[1, 1]", "[2, 2]", "[3, 1]"]

     ["a", "b", "c", "d"].SelectIterate(index,x => [index, x])
     [[0,"a"],[1,"b"],[2,"c"],[3,"d"]]

## Select many

Takes every sequence item and adds them together. All the items must be an array. Note: the same result is obtained by using function .Sum. However, SelectMany is recomended because it is much faster. SelectMany is based on extensioning memory slot size instead of creating new memory slot for every new item. This way there is only one memory usage instead of one for every expansion of array.

#### Example:
     [[1,1],[1,1,2],[2,2],[1,1,2,1]].SelectMany()
     [1,1,1,1,2,2,2,1,1,2,1]

     [[1,1],[1,1,[2]],[2,2],[1,1,2,1]].SelectMany()
     [1,1,1,1,[2],2,2,1,1,2,1]

     [["a"], ["b"], ["c"], ["d", "e"],["z"]].SelectMany()
     ["a","b","c","d","e","z"]


## SelectManyFn

Sumps up the items changed by lambda function. Every result of lambda expresion must be an array.

#### Example:
     [[1,1],[1,1,2],[2,2],[1,1,2,1]].SelectManyFn(a=>a.Select(x => x + 1))
     [2,2,2,2,3,3,3,2,2,3,2]

     [["a"], ["b"], ["c"], ["d", "e"],["z"]].SelectManyFn(a=>a.Select( x => x + "1"))
     ["a1","b1","c1","d1","e1","z1"]

     [ { a := [1] }, { a := [5] }, { a := [10] }].SelectManyFn(i => i.a*100 )
     [100,500,1000]

## Maximal value

### Get maximal value
> <pre><i>array</i>.<b>Max(</b> [ item => exp. : <u>number or string</u> ] <b>)</b> : <u>number or string</u></pre>

#### Examples
    # exp 1
    [ 1, 5 ].Max()
    | 5
    
    # exp 2
    [ "Aa", "aa", "ab" ].Max()
    | "aa"
    
    # exp 3
    [ { a = 1 }, { a = 5 } ].Max( a => a.a )
    | 5

### Get array item with maximal value
> <pre><i>array</i>.<b>MaxBy(</b> item => exp. : <u>number or string</u> <b>)</b> : <u>array item</u></pre>

#### Examples
    # exp 1
    [ { a = 1 }, { a = 5 } ].MaxBy( a => a.a )
    | { a = 5 }

### Get index of maximal value
> <pre><i>array</i>.<b>IndexOfMax(</b> [ item => exp. : <u>number or string</u> ] <b>)</b> : <u>number</u></pre>

#### Examples
    # exp 1
    [ 1, 5 ].IndexOfMax()
    | 1
    
    # exp 2
    [ "Aa", "aa", "ab" ].IndexOfMax()
    | 1
    
    # exp 3
    [ { a = 1 }, { a = 5 } ].IndexOfMax( a => a.a )
    | 1


## Minimal value

### Get minimal value
> <pre><i>array</i>.<b>Min(</b> [ item => exp. : <u>number or string</u> ] <b>)</b> : <u>number or string</u></pre>

#### Examples
    # exp 1
    [ 1, 5 ].Min()
    | 1
    
    # exp 2
    [ { a = 1 }, { a = 5 } ].Min( a => a.a )
    | 1

### Get array item with minimal value
> <pre><i>array</i>.<b>MinBy(</b> item => exp. : <u>number or string</u> <b>)</b> : <u>array item</u></pre>

#### Examples
    # exp 1
    [ { a = 1 }, { a = 5 } ].MinBy( a => a.a )
    | { a = 1 }

### Get index of minimal value
> <pre><i>array</i>.<b>IndexOfMin(</b> [ item => exp. : <u>number or string</u> ] <b>)</b> : <u>number</u></pre>

#### Examples
    # exp 1
    [ 1, 5 ].IndexOfMax()
    | 0
    
    # exp 2
    [ { a = 1 }, { a = 5 } ].IndexOfMax( a => a.a )
    | 0


## Order array

### By one "column"
> <pre><i>array</i>.<b>OrderByAscending(</b> item => exp. : <u>number or string</u> <b>)</b> : <u>array</u></pre>
> <pre><i>array</i>.<b>OrderByDescending(</b> item => exp. : <u>number or string</u> <b>)</b> : <u>array</u></pre>

#### Example
    # exp 1
    [ 10, 5 ].OrderByAscending( a => a )
    | [5,10]

    # exp 2
    [ {a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].OrderByAscending( c => c.b )
    | [{a = 5, b = 15},{a = 1, b = 20},{a = 1, b = 50}]
    
    # exp 3
    [ { FirstName = "Michel", Surname = "Gibbon"    },  
      { FirstName = "Kenton", Surname = "Hunnicutt" },
      { FirstName = "Michel", Surname = "Cripe"     },
      { FirstName = "Damion", Surname = "Damiani"   },
      { FirstName = "Daniel", Surname = "Baylis"    }].OrderByAscending( user => user.FirstName )
    | [
    |   {FirstName = "Damion", Surname = "Damiani"},
    |   {FirstName = "Daniel", Surname = "Baylis"},
    |   {FirstName = "Kenton", Surname = "Hunnicutt"},
    |   {FirstName = "Michel", Surname = "Gibbon"},
    |   {FirstName = "Michel", Surname = "Cripe"}
    | ]


    # exp 4
    [ 10, 5 ].OrderByDescending(a=>a)
    | [10,5]

    # exp 5
    [ {a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].OrderByDescending( c => c.b )
    | [{a = 1, b = 50},{a = 1, b = 20},{a = 5, b = 15}]

    # exp 6
    [ { FirstName = "Michel", Surname = "Gibbon"    },  
      { FirstName = "Kenton", Surname = "Hunnicutt" },
      { FirstName = "Michel", Surname = "Cripe"     },
      { FirstName = "Damion", Surname = "Damiani"   },
      { FirstName = "Daniel", Surname = "Baylis"    }].OrderByDescending( user => user.FirstName )
    | [
    |   {FirstName = "Michel", Surname = "Gibbon"},
    |   {FirstName = "Michel", Surname = "Cripe"},
    |   {FirstName = "Kenton", Surname = "Hunnicutt"},
    |   {FirstName = "Daniel", Surname = "Baylis"},
    |   {FirstName = "Damion", Surname = "Damiani"}
    | ]


### By more columns
> <pre><i>array</i>.<b>OrderByAscendingMore(</b> ( item => exp. : <u>number or string</u> )[] <b>)</b> : <u>array</u></pre>
> <pre><i>array</i>.<b>OrderByDescendingMore(</b> ( item => exp. : <u>number or string</u> )[] <b>)</b> : <u>array</u></pre>

#### Example
    # exp 1
    [ {a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].OrderByAscendingMore( [ c => c.a, c => c.b ] )
    | [{a = 1, b = 20},{a = 1, b = 50},{a = 5, b = 15}]
    
    # exp 2
    [ { FirstName = "Michel", Surname = "Gibbon"    },  
      { FirstName = "Kenton", Surname = "Hunnicutt" },
      { FirstName = "Michel", Surname = "Cripe"     },
      { FirstName = "Damion", Surname = "Damiani"   },
      { FirstName = "Daniel", Surname = "Baylis"    }].OrderByAscendingMore( [ user => user.FirstName, user => user.Surname ] )
    | [
    |   {FirstName = "Damion", Surname = "Damiani"},
    |   {FirstName = "Daniel", Surname = "Baylis"},
    |   {FirstName = "Kenton", Surname = "Hunnicutt"},
    |   {FirstName = "Michel", Surname = "Cripe"},
    |   {FirstName = "Michel", Surname = "Gibbon"}
    | ]

    
    # exp 3
    [ {a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].OrderByDescendingMore( [ c => c.a, c => c.b ] )
    | [{a = 5, b = 15},{a = 1, b = 50},{a = 1, b = 20}]
    
    # exp 4
    [ { FirstName = "Michel", Surname = "Gibbon"    },  
      { FirstName = "Kenton", Surname = "Hunnicutt" },
      { FirstName = "Michel", Surname = "Cripe"     },
      { FirstName = "Damion", Surname = "Damiani"   },
      { FirstName = "Daniel", Surname = "Baylis"    }].OrderByDescendingMore( [ user => user.FirstName, user => user.Surname ] )
    | [
    |   {FirstName = "Michel", Surname = "Gibbon"},
    |   {FirstName = "Michel", Surname = "Cripe"},
    |   {FirstName = "Kenton", Surname = "Hunnicutt"},
    |   {FirstName = "Daniel", Surname = "Baylis"},
    |   {FirstName = "Damion", Surname = "Damiani"}
    | ]

## Filter desired values out
> <pre><i>array</i>.<b>Where(</b> item => exp. : <u>bool</u> <b>)</b> : <u>array</u></pre>

#### Example
    # exp 1
    [ 10, 5, 2, 5, 8, 6, 3, 5 ].Where( a => a > 5 )
    | [10,8,6]
    
    # exp 2
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Where( c => c.b >= 20 )
    | [{a = 1, b = 50},{a = 1, b = 20}]
    
    # exp 3
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Where( c => c.b == 15 )
    | [{a = 5, b = 15},{a = 10, b = 15}]


## Find first occurrence of desired value
> <pre><i>array</i>.<b>Find(</b> item => exp. : <u>bool</u> <b>)</b> : <u>array item</u></pre>
> <pre><i>array</i>.<b>FindOrDefault(</b> ( item => exp. : <u>bool</u>, defaultValue <b>)</b> : <u>array item or defaultValue</u></pre>

`Find()` function throw an error if the array does not contain the desired item. Instead, `FindOrDefault()` function uses the `defaultValue`.

#### Examples
    # exp 1
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Find( c => c.b == 15 )
    | {a = 5, b = 15}

    # exp 2
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].FindOrDefault( c => c.b == 15, { a = 0, b = 0 } )
    | {a = 5, b = 15}

    # exp 3
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].FindOrDefault( c => c.b == 12, { a = 0, b = 0 } )
    | {a = 0, b = 0}


## Take and Skip
> <pre><i>array</i>.<b>Take(</b> numberOfTakenItems : <u>number</u> <b>)</b> : <u>array</u></pre>
> <pre><i>array</i>.<b>Skip(</b> numberOfSkippedItems : <u>number</u> <b>)</b> : <u>array</u></pre>

#### Examples
    # exp 1 - Take
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Take( 1 )
    | [{a = 1, b = 50}]


    # exp 2 - Skip
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Skip( 1 )
    | [
    |   {a = 5, b = 15},
    |   {a = 1, b = 20},
    |   {a = 10, b = 15}
    | ]

## Reverse order
> <pre><i>array</i>.<b>Reverse()</b> : <u>array</u></pre>

#### Examples
    # exp 1
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Reverse()
    | [
    |   {a = 10, b = 15},
    |   {a = 1, b = 20},
    |   {a = 5, b = 15},
    |   {a = 1, b = 50}
    | ]


## Aggregate value
> <pre><i>array</i>.<b>Aggregate(</b> startValueForAggregate : <u>any</u>, aggregatedValue : <u>any</u>, ( item => exp. : <u>any</u> <b>)</b> : <u>any</u></pre>

#### Examples
    # exp 1
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Aggregate( 15, c, d => c + d.b )
    | 115

    # exp 2
    indices  := [ [ 1, 2, 3 ], [ 4, 5, 6 ], [ 7, 8, 9 ] ]
    joinList := indices.Aggregate( [], a, b => a + b )
    print joinList
    | [1,2,3,4,5,6,7,8,9] 

## Aggregate Iterate

Adds index of iteration value and returns the last iteration value.

#### Example:
     [10, 10, 10].AggregateIterate( 0,(index,accumulator,value => accumulator+value))
     30

     [1.0, 4.0, 4.1, 2.1].AggregateIterate(-3.0,(index,accumulator,value => accumulator-value+index))
     1# -3.0 - 1.0 + 0 = -4.0
     2# -4.0 - 4.0 + 1 = -7.0
     3# -7.0 - 4.1 + 2 = -9.1
     4# -9.1 - 2.1 + 3 = -8.2
     -8.2

     [100, 100, 100, 100].AggregateIterate( 0,(index,accumulator,value => (accumulator+value)*index))
     0# - (000+100)*0 = 0
     1# - (000+100)*1 = 100
     2# - (100+100)*2 = 400
     3# - (400+100)*3 = 1500
     1500

## Combine arrays (Zip)
> <pre><i>array1</i>.<b>Zip(</b> array2: <u>array</u>, ( array1Item, array2Item => exp. : <u>any</u> <b>)</b> : <u>array</u></pre>

#### Example
    # exp 1
    [ { a = 1,  b = 50 },
      { a = 5,  b = 15 },
      { a = 1,  b = 20 },
      { a = 10, b = 15 } ].Zip( [ 1, 2, 3, 4], ( c, d => c{ b = d } ) )
    | [
    |   {a = 1, b = 1},
    |   {a = 5, b = 2},
    |   {a = 1, b = 3},
    |   {a = 10, b = 4}
    | ]

## Group by same values (Collect, Buckets)
> <pre><i>array1</i>.<b>CollectBy(</b> item => exp. : <u>number or string</u> <b>)</b> : <u>array of Buckets</u></pre>

Function `CollectBy()` returns a array of `Buckets`, see examples.

#### Examples
    # exp 1
    [ { a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].CollectBy( c => c.a ).Buckets.Select( bucket => bucket.Items[0] )
    | [{a = 1, b = 50},{a = 5, b = 15}]

    # exp 2
    buckets := [ { a = "A", b = 50 }, { a = "B", b = 15 }, { a = "A", b = 20 } ].CollectBy( c => c.a ).Buckets
    buckets.Select( bucket => bucket.Items[0] )
    | [{a = "A", b = 50},{a = "B", b = 15}]

    # exp 3
    buckets.Select( bucket => { name := bucket.Items[0].a sum := bucket.Items.SumItems( i => i.b ) } )
    | [
    |   {name = "A", sum = 70},
    |   {name = "B", sum = 15}
    | ]


## Summations

### Summation
> <pre><i>array</i>.<b>Sum</b> : <u>number</u></pre>
> <pre><i>array</i>.<b>SumItems(</b> [ item => exp. : <u>number</u> ] <b>)</b> : <u>number</u></pre>

#### Examples
    # exp 1
    [ 10, 5 ].Sum
    | 15

    # exp 2
    [ 10, 5 ].SumItems()
    | 15

    # exp 3
    [ { a = 1, b = 50 }, { a = 5, b = 15 }, { a = 1, b = 20 } ].SumItems( c => c.b )
    | 85

### Cumulative summation
> <pre><i>array</i>.<b>CumulativeSums</b> : <u>array</u></pre>

#### Example
    # exp 1
    [ 10, 5, 20 ].CumulativeSums
    | [10,15,35]

    # exp 2
    [ 10, 5, 25 ].GetCumulativeSums()
    | [10,15,40]


## Check array items

### All of items meets the condition
> <pre><i>array</i>.<b>All(</b> item => exp. : <u>bool</u> <b>)</b> : <u>bool</u></pre>

#### Examples
    # exp 1
    [ 10, 5, 25 ].All(c => c > 15)
    | False

    # exp 2
    [ 10, 5, 25 ].All(c => c > 0)
    | True

### Any of items meets the condition
> <pre><i>array</i>.<b>Any(</b> item => exp. : <u>bool</u> <b>)</b> : <u>bool</u></pre>

#### Examples
    # exp 1
    [ 10, 5, 25 ].Any(c => c > 15)
    | True

    # exp 3
    [ 10, 5, 25 ].Any(c => c < 0)
    | False

## Array properties

### Count of items
> <pre><i>array</i>.<b>Count</b> : <u>number</u></pre>

#### Example
    # exp 1
    [ 10, 5 ].Count
    | 2


### Empty array
> <pre><i>array</i>.<b>IsEmpty </b> : <u>bool</u></pre>

#### Examples
    # exp 1
    [].IsEmpty
    | True

    # exp 2
    [10,5].IsEmpty
    | False


## Array operations

### Multiply array by number or unit
> <pre>( <i>array</i> : <u>array of number</u> <b>*</b> value : <u>number or unit</u> ) : <u>array of numbers</u></pre>
> <pre>[].<b>MultiplyElements(</b> <i>array</i> : <u>array of number</u>, value : <u>number or unit</u> ) : <u>array of numbers</u></pre>

#### Examples
    # exp 1
    [10,5,25] * 2.5
    | [25,12.5,62.5]

    # exp 2
    [10,5,25] * Unit.mm
    | [0.01,0.005,0.025]

    # exp 3
    [].MultiplyElements([10,5,25], 2.5)
    | [25,12.5,62.5]


### Array divide by unit
> <pre>( <i>array</i> : <u>array of number</u> <b>/</b> value : <u>unit</u> ) : <u>array of numbers</u></pre>

#### Examples
    # exp 2
    [10,5,25] / Unit.mm
    | [10000,5000,25000]

## Array merging

### Basic array merging
> <pre>( <i>arrayFirst</i> : <u>array of any</u> <b>+</b> <i>arraySecond</i> : <u>array of any</u> ) : <u>array of any</u></pre>

#### Example
    # exp 1
    [ 10, 50, 25 ] + [ 5, 2]
    | [10,50,25,5,2]

### Merge without same values
> <pre><i>arrayFirst</i>.<b>MergeDoubles(</b> <i>arraySecond</i> : <u>array of number</u>, precision : <u>number</u> ) : <u>array of numbers</u></pre>

Function merge same value from both array into one array. The values are compared according to the specified precision.

    # exp 1
    [0,2,2,3,4,4,5].MergeDoubles([1,3,4.00005,5.5], 0.005) 
    | [0,1,2,2,3,4,4,5,5.5]


## Array multiplication 
> <pre>( numberOfDuplications : <u>number</u> <b>*</b> <i>array</i> : <u>array of any</u> ) : <u>array of any</u></pre>
> <pre>[].<b>Mul(</b> numberOfDuplications : <u>number</u>, <i>array</i> : <u>array of any</u> ) : <u>array of any</u></pre>

#### Examples
    # exp 1
    5 * [ 10, 5, 25 ]
    | [10,5,25,10,5,25,10,5,25,10,5,25,10,5,25]

    # exp 2
    [].Mul( 5, [ 10, 5, 25 ] )
    | [10,5,25,10,5,25,10,5,25,10,5,25,10,5,25]
    
    # exp 3
    [ 1, 2, 3 ] + [ 10, 5, 25 ] * 2
    | [1,2,3,20,10,50]

    # exp 4
    [ 1, 2, 3 ] + 2 * [ 10, 5, 25 ]
    | [1,2,3,10,5,25,10,5,25]
    

## Spacings

### Basic spacings
> <pre><i>array</i>.<b>GetSpacings()</b> : <u>array or number</u></pre>

#### Examples
    # exp 1
    [ 10, 5, 25 ].GetSpacings()
    | [-5,20]

    # exp 2
    [ 10, 15, 25 ].GetSpacings()
    | [5,10]

Note: GetSpacings() function returns _double_.



### Masked spacings summations
> <pre><i>spanArray</i>.<b>MaskedSpanSums(</b> maskArray <u>array of 0 and 1</u> <b>)</b> : <u>array of number</u></pre>

The `maskArray` must be one item longer then `spanArray`. And the `maskArray` must contain only digits 1 or 0.

#### Examples
    # exp 1
    [ 3, 3, 3, 3, 3, 3, 3, 3 ].MaskedSpanSums( [ 1, 1, 1, 0, 1, 0, 0, 1, 1 ] )
    | [3,3,6,9,3]

## Replacement

Particular item of an array can be replaced by another one by the following sequence:

    ReplaceOne := array, index, value => (Fcs.Converters.EnumerableRange(array.Count).Select( n => (n==index) ? value : array[n]))

#### Example

    c = ReplaceOne([1,2,3,4,5,6], 2, 3.3)    gives    [1,2,3.3,4,5,6]

If more items need to be replaced, the following transcription is suitable:

    aa = [[2,3.1],[4,1.5]]

    bb = [1,2,3,4,5,6]

    cc = Fcs.Converters.EnumerableRange(bb.Count).Select( n => aa.FindOrDefault(p => p[0] == n, [0, bb[n]])[1] )


## Other
    # exp 1
    [10,5].Empty  : array
    | []

    # exp 2
    [{a=1},{a=5}].ToString() : string
    | "[{a = 1}, {a = 5}]"
