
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