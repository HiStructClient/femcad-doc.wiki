A document is one method of output. Document is used to generate technical reports etc.

Main frame of a document:

    SimpleDocument := Fcs.Reporting.Document{
       TitleBlock := Fcs.Reporting.Paragraph ( rw => "This is TitleBlock."),
       DefaultSetup := Fcs.Reporting.Setup{
          GenerateTableOfContent  := True,
          Numbered := False,
          Collapsible := True,
      },
       Collapsed := True,
       #...
       Children := [
          child1,
          child2
       ]
    }
![](C:\Users\Malekith\Desktop\Výstřižek.jpg)