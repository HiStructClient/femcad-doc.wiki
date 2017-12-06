## Using strings in FemCad scripting

Basic string definiton uses quotation marks

> <pre> "this is a string"

### Composition of strings

String can be composed using + sign

#### example

    A := "First name"
    B := "Last name"
    C := A + ", " + B

gives

    C := "First name, Last name"

### Convert double into string

> <pre> <i>array</i>.ToString(<i>digits wanted</i>)

#### example
    A := 35.6568465
    B := A.ToString("0.0")

gives

    B := "35.65"

### Substring 

It is possible to extract a substring from particular one.

> <pre> <i>string</i>.Substring(<i>number</i>)

> <pre> <i>string</i>.Substring(<i>number, number</i>)

#### example
    name := "IPE 360"
    type := name.Substring(0,3)
    height := name.Substring(4)

gives
    
    type := "IPE"
    height := "360"


