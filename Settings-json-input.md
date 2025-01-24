Nastavovací app-komponenta (Settings.fcc) má možnost poslat si do komponent kus svého jsonu.
Mohlo by to pomoci v podobných případech, kdy se třeba nevyplatí zakládat v Settings.fcc speciální zaškrtávadlo.

V Settings.fcc by se například mohl zapsat do tohoto vstupu třeba "showHbcSheetingButtons":false a ve wall loop model kontrolovat
res.f.fGetProp( generalSettings.featureTogglesObj, "showHbcSheetingButtons", True )
(Je potřeba použít bezpečné čtení parametru (showHbcSheetingButtons), protože nemusí existovat)

Aby nevznikl zmatek v tom, které parametry (přepínače) už jsou někde použity, zde je evidence:

    "showHbcSheetingButtons":false (přidáno TB 6.1.2025 v master)
    "defaultMaterialLayerPropertyInputType":"gallery" (přidáno TB 24.1.2025 v master pro Venly)