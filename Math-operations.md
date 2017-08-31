1. [Rounding] (#rounding-of-value)
2. [Integer extraction] (#integer-extraction)
3. [Odd or even number] (#odd/even-determination)


## Rounding of value

Following function rounds single value to specified number of decimal digits
> <pre> Round(<i>array,number</i>)

example

    a := 123.456789
    b := Round(a,2)

gives

    b := 123.46

If array is to be rounded, it must be done per selection

    a := [1.23456,0.0001, 55.555]
    b := a.Select( i => Round(i,1))

gives

    b := [1.2, 0, 55.6]
## Rounding down/up

Following tips helps to round down/up, althoug there is not a dedicated function for this

> <pre> rounding down => Round (a - 0.4999999999)

> <pre> rounding up => Round (a + 0.4999999999)

such functions can be also references
> <pre> res.f.RoundDown

> <pre> res.f.RoundUp

## Integer extraction

Following function returns integer of a number
> <pre> Math.ToInteger(<i>number</i>)

example

    a := 123.456
    b := Math.ToInteger(a)

gives

    b := 123

If you need an iteger from each item of an array, it must be done per selection

    a := [1.23456,0.0001, 55.555]
    b := a.Select( i => Math.ToInteger(i))

gives

    b := [1, 0, 55]


## Odd/Even determination

Following function determines whether particular integer is odd or even

> <pre> isOdd := i => (i-2*Math.ToInteger(i/2))!=0