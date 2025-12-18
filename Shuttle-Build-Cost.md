`DA_TechConfig_ShuttleBuildCost` controls the cost modifiers for building shuttles.

- Item 1:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.75
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Shuttlebay.EfficientDesign

- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_ShuttleBuildCost

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_ShuttleBuildCost:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/Shuttles/DA_TechConfig_ShuttleBuildCost.2

- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_ShuttleBuildCost

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:
      
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_ShuttleBuildCost:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
        ObjectPath: /Game/STVoyager/Shuttles/DA_TechConfig_ShuttleBuildCost.0