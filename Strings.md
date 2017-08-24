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



