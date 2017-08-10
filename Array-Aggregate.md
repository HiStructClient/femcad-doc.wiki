# Aggregate 

Aggregate can be used following way

### Input

    indices := [[1,2,3],[4,5,6],[7,8,9]]
    joinList := indices.Aggregate([],a,b=>a+b)
    print joinList 

### Output

    [1,2,3,4,5,6,7,8,9]

### Pozor na závorky

    #pokud je v prvním argumentu výraz, tak Aggregate funguje i bez závorek...
    A  := [1,2,3].Aggregate( 2 * [1,2] * 2, a, b => a + [b*200]) 
    # nebo i
    A1 := [1,2,3].Aggregate( [], a, b => a + [b*200]) 
    
    # pokud je prvním argumentem odkaz na proměnnou, dojde bez závorek k chybě...
    Ca := [1,2]
    C  := [1,2,3].Aggregate( Ca, a, b => a + [b*200] )  # error
    
    # se závorkami funguje...
    Ba := [1,2]
    B  := [1,2,3].Aggregate(Ba, ( a, b => a + [b*200] ) )
