A document is one method of output. Document is used to generate technical reports etc. Document is composed of multiple children. 

A simple example of a document with 2 children:

    SimpleDocument := Fcs.Reporting.Document{
       TitleBlock := Fcs.Reporting.Paragraph ( rw => "This is TitleBlock."),
       DefaultSetup := Fcs.Reporting.Setup{
          GenerateTableOfContent  := False,
          Numbered := False,
          Collapsible := True,
          },
       Collapsed := True,
       #...
       Children := [
          chapterChild,
          tableChild
       ]
    }
    
    chapterChild := Fcs.Reporting.Chapter{
       Title := "I am chapterChild's title.",
       Children :=[
          FCS.Reporting.Paragraph{
          TextFn = rw => "I am the first paragraph."
          }
        ]
    }
    tableChild := Fcs.Reporting.Table{
       Title := "I am tableChild's title.",
       Header := Fcs.Reporting.Table.Row("Column 1 Heading", "Column 2 Heading", "Column 3 Heading"),
       Body := [Fcs.Reporting.Table.Row([ Fcs.Reporting.Paragraph(rw => "Data 1"), Fcs.Reporting.Text( "sloupec2"), Fcs.Reporting.Text( "sloupec3")] )]
    }

![](https://github.com/HiStructClient/femcad-doc/blob/master/_pic/FemCad_Tomas_Fcs_Document_1.PNG)

