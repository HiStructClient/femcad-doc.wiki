A document is one method of output. Document is used to generate technical reports etc.

`TrussTrussJointDoc := Fcs.Reporting.Document{
   TitleBlock := Fcs.Reporting.Paragraph ( rw => "Truss-truss connection design."),
   DefaultSetup := Fcs.Reporting.Setup{
     # GenerateTableOfContent  := True,
      Numbered := False,
      Collapsible := True,
      Units := unitSetup
      },
   Collapsed := True,
   #...
   Children := [
      child1,
      child2
   ]
}`