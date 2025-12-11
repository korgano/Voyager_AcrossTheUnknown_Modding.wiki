`DA_TechConfig_Workshop_Level2` controls the modifiers for the level 2 Workshop upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      Offset: 0.5
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Workshop.ViidianWeldingDevice
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_Workshop_Level2

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      DefaultInputValue: 0.5
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_Workshop_Level2:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Workshop_Level2.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_Workshop_Level2

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_Workshop_Level2:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Workshop_Level2.0