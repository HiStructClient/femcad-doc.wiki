After AnalysisCase is defined, results (internal forces, deformations, EN checks etc.) can be obtained. Main class that handles results and checks is res.En.Steel.EnSimpleBeamCheck.

    myEnCheckClass := res.En.Steel.SimpleBeamCheck{ 
      AnalysisCase,
      SingleBeam    := beamParts[beam],
      BeamsCount    := 1,
      BeamPathFn    := beamPathFn(beam),
      IgnoredLayers := [],
      AllBeamsSelector := Fcs.Assembly.BeamByPath( beamPathStringFn(beam) ) }

List of extreme internal forces can be get by calling:

    myExtremesOnResultParts := myEnCheckClass.ExtremesOnResultParts

Document with all internal force is assembled in the EnSimpleBeamClass:
    AllInForcesDoc := myEnCheckClass.ResultTable

List of EN checks can be get by calling:

    myBeamEnChecks := myEnCheckClass.Select( beam => [
       beam.AllAxialForceChecks,
       beam.AllBendingMomentChecks,
       beam.AllShearForceChecks,
       beam.AllBucklingYyChecks,
       beam.AllBucklingZzChecks,
       beam.AllAxialAndBendingBucklingYyChecks,
       beam.AllAxialAndBendingBucklingZzChecks,
       beam.AllDisplacementChecks,
       ]
    )

Document with all the conducted checks is assembled in the EnSimpleBeamClass:
    AllBeamsEnCheckTables := myEnCheckClass.checkTablesFn(("Title"), myBeamEnChecks,True ) )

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


