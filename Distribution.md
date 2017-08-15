## Distribution

Generates multiple gblocks using repetition
> <pre> distribution <i>{name}</i> gclass {<i>gclass name</i>} lcs (<i>coordinate system</i>) transformation translation direction {<i>vector</i>}
> <pre> repetitions count (<i>number</i>) spacings ([<i>array of numbers</i>]) specialization ithparameters {<i>class parameters updater</i>}</pre>

example

    count:= 5
    span := 5.5 * Unit.m
    distribution 1 gclass {frame} lcs (GCS) transformation translation direction {1,0,0} repetitions count (count) spacings ([span,span,span]) specialization ithparameters {}

![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/FemCAD_2017-08-15_16-51-10.png)