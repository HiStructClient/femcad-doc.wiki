In order to perform FEM analysis, several classes has to be defined. The main class which triggers the FemCAD calculation is AnalysisCase:

    AnalysisCase := res.comp.AnalysisCase{ 
       AnalysisClass := BeamModel,              # Model gclass needs to be defined.
       MeshConnect   := ac.MeshConnect{ 
          ConnectRules := Fcs.Mesh.ConnectRules{
            Rules := [ Fcs.Mesh.ConnectRules.ConnectClub{ Entities := Fcs.Assembly.All } ] 
            },
          AutoConnect := True },                                                                
       ResultCase := Fcs.Analysis.ResultCase(Fcs.Action.LoadCase{ Name := "default" } ) }    # Name of a load case.

Meshing properties can be defined in this class. Pay attention to AutoConnect definition (True or False ... ). Critical parameter to AnalysisClass is Model of the structure.

Model contains:

    Geometry class: a gblock of SimpleBeamClasses or similar,
    Supports class: a gblock with set of res.comp.SupportVertexes or similar,
    Loads class:    a gblock with set of res.fit.LoadVertexes or similar.


Every SimpleBeamClass should have a buckling restraint (res.fit.BbRestraint) defined. Parameters of BucklingRestraint are:  
      Type according to fixed directions: 
           0.. none, 
           1.. yy, 
           2.. zz,
           3..both yy and zz.
      DeltaX: distance from start of a SimpleBeamClass.
      Sign size.
      isVisible.

.. to be continued.