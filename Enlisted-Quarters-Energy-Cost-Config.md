`DA_TechConfig_EnlistedQuartersEnergyCost` controls the upgrade modifier for cloaking device energy cost.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **Offset**: -1.0

    **RequiredTech**:

      TagName: Tech.Crew.Quarters.OptimizedEnergyConsumption

- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_EnlistedQuartersEnergyCost

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **TechParams**:

      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_EnlistedQuartersEnergyCost:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_EnlistedQuartersEnergyCost.2

- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_EnlistedQuartersEnergyCost

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue

    **Params**:

        ObjectName: STVTechDrivenOffset'DA_TechConfig_EnlistedQuartersEnergyCost:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_EnlistedQuartersEnergyCost.0