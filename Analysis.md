In order to perform FEM analysis, several classes has to be defined. The main class which triggers the FemCAD calculation is AnalysisCase. Meshing properties can be defined in this class. Pay attention to AutoConnect definition (True or False). Example:

    AnalysisCase := res.comp.AnalysisCase{ 
       AnalysisClass := BeamModel,              # Model gclass needs to be defined.
       MeshConnect   := ac.MeshConnect{ 
          ConnectRules := Fcs.Mesh.ConnectRules{
            Rules := [ Fcs.Mesh.ConnectRules.ConnectClub{ Entities := Fcs.Assembly.All } ] 
            },
          AutoConnect := True },                                                                
       ResultCase := Fcs.Analysis.ResultCase(Fcs.Action.LoadCase{        # Name of a result case.
          Name := "All ULS-Fundamental" } )   
       ResultCaseSLS := Fcs.Analysis.ResultCase(Fcs.Action.ResultClass{  # Another result case.
          Name = "All SLS quasi permanent" }),
       LoadGroups       := LoadGroups.All,    # LoadGroups need to be defined, see below.
       LoadCases        := LoadCases.All,     # LoadCases  need to be defined, see below.
       LoadCombinations := AllEnvelopes,      # LoadCombinations need to be defined, see below.
       ResultClasses    := rsClass.All   }    # ResultClasses need to be defined, see below.

Critical parameter to AnalysisClass is Model of the structure. Model contains:

    Geometry: a gblock of SimpleBeamClasses or similar,
    Supports: a gblock with set of res.comp.SupportVertexes or similar,
    Loads:    a gblock with set of res.fit.LoadVertexes or similar.

In order to conduct an analysis with load combinations, LoadCases, LoadGroups, ResultClasses and the following must be defined:

    myDesignSituation:= res.fit.DesignSituation{ 
    Name          := "myDesignSituation",
    HumanName     := "My Situation Canopy",
    Description   := "Loading according to EN1991.",
    EnvelopeSetGenerators  := [
       EnSet{
          NameRoot    := "C-",
          Content     :=  LoadGroups.All , 
          Equations   := ["Eq.6.10", "Eq.6.16b"],      # What equations from EN 1991 should be used.
          LimitStates := [ "ULS-Fundamental-STR/GEO(B)", "SLS-Quasi-permanent" ] } ] } 

    AllEnvelopes := myDesignSituation.Content.Envelopes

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

.. to be continued.