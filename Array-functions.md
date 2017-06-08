# Max

    [1,5].Max()
    [{a=1},{a=5}].Max(a=>a.a)
    [{a=1},{a=5}].MaxBy(a=>a.a)
    [1,5].IndexOfMax()
    [{a=1},{a=5}].IndexOfMax(a=>a.a)

# Min

    [1,5].Min()
    [{a=1},{a=5}].Min(a=>a.a)
    [{a=1},{a=5}].MinBy(a=>a.a)
    [1,5].IndexOfMin()
    [{a=1},{a=5}].IndexOfMin(a=>a.a)

    [{a=1},{a=5}].IndexOfMin(a=>a.a)

    [10,5].OrderByAscending(a=>a)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20}].OrderByAscending(c => c.b)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20}].OrderByAscendingMore([c=>c.a, c=>c.b])

    [10,5].OrderByDescending(a=>a)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20}].OrderByDescending(c => c.b)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20}].OrderByDescendingMore([c=>c.a, c=>c.b])

    [10,5,2,5,8,6,3,5].Where(a=>a>5)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Where(c=>c.b>=20)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Where(c=>c.b==15)

    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Find(c=>c.b==15)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].FindOrDefault(c=>c.b==15, {a=0, b=0})
    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].FindOrDefault(c=>c.b==12, {a=0, b=0})

    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Take(1)
    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Skip(1)

    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Reverse()



    [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Aggregate(15, c, d => c + d.b)


    print [{a=1, b=50},{a=5,b=15},{a=1,b=20},{a=10,b=15}].Zip( [ 1, 2, 3, 4], (c, d => c{ b= d }))

    print [{a=1, b=50},{a=5,b=15},{a=1,b=20}].CollectBy(c => c.a).Buckets.Select( bucket => bucket.Items[0] )

    [10,5,20].CumulativeSums
    [10,5].Sum
    [10,5].SumItems()
    [{a=1, b=50},{a=5,b=15},{a=1,b=20}].SumItems(c => c.b)

    [].IsEmpty
    [10,5].IsEmpty

    [10,5].Count

    [10,5].Empty


    [10,5,25].GetSpacings()
    [10,5,25].GetCumulativeSums()

    [10,5,25].Any(c => c > 15)
    [10,5,25].All(c => c > 15)

    [].Mul(5, [10,5,25])
    [].MultiplyElements([10,5,25], 2.5)

    [10,5,25] * 2.5
    [10,5,25] * Unit.mm
    [10,5,25] / Unit.mm
    5 * [10,5,25]

    [10,5,25] + [10,5,25] * 2


    [{a=1},{a=5}].ToFCS()
    [{a=1},{a=5}].ToString()

    [3,3,3,3,3,3,3,3].MaskedSpanSums([1,1,1,0,1,0,0,1,1]) 

    [0,2,2,3,4,4,5].MergeDoubles([1,3,4.00005], 0.005) # spojí dvě pole, stejné hodnoty jsou vyhodnoceny na základě zadaného čísla
