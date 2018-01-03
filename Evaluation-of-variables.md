<b>Do you wonder why you should use :=  or = in FemCad scripting?</b>

The author of FemCad suggest the following:
* for definition of main variables in gclass please use :=
* inside dynamic objects or in updater it does not matter, therefore suggested is shorter =

The reason behind is the following:

    = ... right hand side is evaluated immediately after loading of gclass, regardless the variable is used or not (eager evaluation)

    := ... right hand side is evaluated only in case some variable need the identifier on the left hand side (lazy evaluation)


