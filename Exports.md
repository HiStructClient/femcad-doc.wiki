HiStruct is capable of creating export files.

...

ExportHiearchy allows to set the level of objects assembled into blocks.

From Visual code, its possible to generate exported files with the help of _#fli_report VariableName_ command.

    imgDXFClassUpdate := Fcs.Presentation.DxfUpdateRenderer{
        Model                   = drawingClass.Fcm,
        DrawSettingsFile        = Fcm.GetFileNamePath("OverviewDrw.fcsdrs") ,
        ProjectionSettingsFile  = Fcm.GetFileNamePath("OverviewDrwX.fcsdrv"),
        TemplateDxfFile         = Fcm.GetFileNamePath("dxf_templates\A3_TEMPLATE_SILO_R2000.dxf"),
        AutoZoom                = True,
        DxfSettings             = Fcs.Dxf.ExportSettings{ 
        ExportHierarchy         = False,
        PreserveHierarchy = (
             "gbOpenings"
             + ";;gbMainBuildingBaseShapeModel"
             + ";;gbBuildingExtensionsBaseShapeModels"
             + ";;gbStemSolidsWithOpenings"
             + ";;gbStructure"
             + ";;gbSheetingModel"
             + ";;gbFlashing"
             + ";;gbWallAccessories_pis"
             + ";;gbDownSpouts_pis"
             + ";;gbLogoLabels_pis"
             + ";;gbBaseSlab"
             + ";;gbGeometryDimensions"
             + ";;gbXyMark"
          ),
       },
    #fli_dxf imgDXFClassUpdate