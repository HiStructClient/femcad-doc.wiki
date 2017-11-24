# Speed measuring in FemCad

There are several key features that users require and that can be the key stone for successful business. One of them is **speed** of the software we provide. The speed of software tool is controlled by more aspects but one of the is the code script itself. We should avoid unwanted laps where the evaluation of particular variable takes too long or is repeated many times, although there is no need for it. To discover such places the following trick can be used.
It does not give any immediate solution  - it is just a hint to the developer where to put the focus. And he/she has to re-think the code lines and adapt it if possible. However there are more solutions available...

## 1. Run FemCad using Profile.bat

Open particular *.fcs file in FemCad that is run via Profile.bat. As soon as the file is opened (immediately) close FemCad application. Report in html browser appears.

## 2. Analyse expression speed log

The report in html shows total time, number of calls and allocated memory for individual expressions.

![pic](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/FemCAD_2017-11-24_10-51-10.png)

You can browse the report and evaluate if there is somewhere particular function that is run much more times than the previous one, or that takes looooong time. The report it ordered from the longest expression to the shortest one.

