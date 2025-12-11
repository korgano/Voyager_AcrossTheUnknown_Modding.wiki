`DA_TechConfig_RoomOperationCost` controls the cost modifiers for room construction.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      Multiplier: 0.8
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Offices.StreamlinedConstruction
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_RoomOperationCost

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationCost:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationCost.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_RoomOperationCost

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:

      ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationCost:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationCost.0