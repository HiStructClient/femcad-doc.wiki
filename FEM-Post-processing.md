### GETTING THE RESULTS
After AnalysisCase is defined, results (internal forces, deformations, EN checks etc.) can be obtained. Main class that handles results and checks is res.En.Steel.EnSimpleBeamCheck. This class is critical for the postprocesing. Class parameters are:
 - AnalysisCase ( see wiki page Analysis ),
 - SingleBeam: one SimpleBeamClass we want the results from,
 - BeamsCount: 1 if there is only one unique beam in the model, more if there is a set of similar beams (such as rafter,  purlin..),
 - BeamPathFn: string path to the SimpleBeamClass in AnalysisBlock (could be taken from FemCad Assembly Tree), example of  the function: 

        beamPathFn := r => "AnalysisBlock.Beams.["+ r.ToString() +"]."

 (Note: if the BeamSelector doesnt work properly, try to pass unused parameter for the function: 

        beamPathFn := notUsed => "AnalysisBlock.Beams.dParts["+ r.ToString() +"]."

 - IgnoredLayers: beams in this layer will not be taken into account,
 - AllBeamsSelector: Selector to pick the right beam from structure set (detailed below).


       myEnCheckClass := res.En.Steel.SimpleBeamCheck{ 
          AnalysisCase,
          SingleBeam    := myColumns[0],
          BeamsCount    := 1,
          BeamPathFn    := beamPathFn(columnIdx),
          IgnoredLayers := [],
          AllBeamsSelector := Fcs.Assembly.BeamByPath( beamPathStringFn(columnIdx) ) }


For picking up the desired simpleBeams in structure, multiple selectors can be used:

    Fcs.Assembly.All

    Fcs.Assembly.AllMembers
    Fcs.Assembly.AllBeams
    Fcs.Assembly.AllShells
    Fcs.Assembly.AllVertexSupports

    Fcs.Assembly.ByName("name")
    Fcs.Assembly.BeamByName("string")
    Fcs.Assembly.BeamByPath( "pathString")
    Fcs.Assembly.BeamNameAndRelativeInterval("beamName",relStart,relEnd ) 
    Fcs.Assembly.BeamNameAndAbsoluteInterval("beamName",absStart,absEnd ) 
    Fcs.Assembly.BeamsWithCrossSectionName("cssName")
    Fcs.Assembly.BeamsByLayer("layerName")
    Fcs.Assembly.ShellsByLayer("layerName")
    Fcs.Assembly.BeamsInLayer("layerName")
    Fcs.Assembly.ShellsInLayer("layerName")
    Fcs.Assembly.MembersInLayer("layerName")

Selectors can be combined by Fcs.Assembly.Union(firstSelector, secondSelector).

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


### BUCKLING RESTRAINTS
In order to correctly stability checks, every beam has to have Buckling Restraints (res.fit.BbRestraint) defined. Example of a buckling restraints definitons:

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
    BucklingSetup.isDrawingOn := True,    # Bucklin restraints will be displayed in FC
    BucklingSetup.Restraints  := [res.fit.BbRestraint{Type := 3, DeltaX := 0 },
                                  res.fit.BbRestraint{Type := 1, DeltaX :=  15 }],
    }

Note that even the beams connected to other beams need Buckling restraints at the start and at the end defined.
Parameters of BucklingRestraints are:  

    Type according to fixed directions: 
           0.. none, 
           1.. yy, 
           2.. zz,
           3..both yy and zz.
    DeltaX: distance from start of a SimpleBeamClass.
    Sign size.
    isVisible.




