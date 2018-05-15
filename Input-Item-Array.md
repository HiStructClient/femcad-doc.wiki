## InputItemArray

There are two types of InputItemArray: with EditableCount True and False.


The InputItemArray with False EditableCount displays mulitple rows of InputItems - rows are defined in ClassItems property of InputItemClass. Definition of the InputItemClass could look like this:

    InputItemClassType_PeakLoadOther := res.fit.InputItemClass{
       ClassTypeName  := "ClassType_PeakLoadOtherPrototype",
       HumanName      := "Peak load other",
       ClassItems     := [ 
          iiDoubleFn( "Major dead load Fz",         "kN", 0, "inMajorDeadLoadFz"  ),
          iiDoubleFn( "Minor dead load Fz",         "kN", 0, "inMinorDeadLoadFz"  ),
          iiDoubleFn( "Major live load Fz",         "kN", 0, "inMajorLiveLoadFz"  ),
          iiDoubleFn( "Minor live load Fz",         "kN", 0, "inMinorLiveLoadFz"  ),
       ] }

And final InputItemArray with EditableCount := False looks like this:

    InputClass_PeakLoadOther := res.fit.InputItemArray{
       NameSpace         := NameSpace + "InputClass_PeakLoadOther.",
       HumanName         := "Peak load other",
       Identifier        := NameSpace + "inPeakLoadOthersValues",
       EditableCount     := True,
       EditDisableDelete := True,
       ElementPrototype  := InputItemClassType_PeakLoadOther.ParameterItem,
       ElementPrototypes := [InputItemClassType_PeakLoadOther].Select(item => item.ParameterItem),
       VisibilityCondition := inPeakLoadUsed == 10,
       #Actions           := Actions
       } 