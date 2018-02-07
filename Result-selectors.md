
Every SimpleBeamClass should have a buckling restraint (res.fit.BbRestraint) defined. Example of a buckling restraints definitons:

    mySimpleBeam := res.comp.SimpleBeamClass{
    Parts:= [
        res.comp.SimpleBeamPartClass{
            Section := res.css.HE200A,
            Length := 20,
            ...
            } ],
    Lcs := GCS.Tx(LeftExterKneeTop.X).Ty(LeftExterKneeTop.Z).Rz(-ExterLeftK.Angle),
    ...
    LengthLtb := 10,
    BucklingSetup.isDrawingOn := True,    # Bucklin restraints are displayed in FC
    BucklingSetup.Restraints  := [res.fit.BbRestraint{Type := 3, DeltaX := 0 },
                                  res.fit.BbRestraint{Type := 1, DeltaX :=  15 }],
    }

Parameters of BucklingRestraints are:  

    Type according to fixed directions: 
           0.. none, 
           1.. yy, 
           2.. zz,
           3..both yy and zz.
    DeltaX: distance from start of a SimpleBeamClass.
    Sign size.
    isVisible.



Fcs.Assembly.All

AllMembers
AllBeams
AllShells
AllVertexSupports

ByName()
BeamByName("string")
BeamByPath( )
BeamNameAndRelativeInterval(  ) 


