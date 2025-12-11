`DA_TechConfig_NEFG` controls the modifiers for Neuroelectric Field Generator upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.25
  
    **RequiredTech**:
    
      TagName: Tech.Borg.BorgNeuroElectricFieldGenerator.Vinculum-Anti-ViralAgent
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_NEFG

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 0.0
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_NEFG:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_NEFG.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_NEFG

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_NEFG:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_NEFG.0