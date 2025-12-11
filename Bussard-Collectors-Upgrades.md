`DA_TechConfig_Tech_Bussard_Collectors` controls the modifiers for Bussard Collector upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 0.35
  
    **RequiredTech**:
    
      TagName: Tech.Science.BussardCollectors.BussardCollectors
- Item 2:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 0.5
  
    **RequiredTech**:
    
      TagName: Tech.Science.BussardCollectors.Level2
- Item 3:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_2

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 0.65
  
    **RequiredTech**:
    
      TagName: Tech.Science.BussardCollectors.Level3
- Item 4:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_Tech_Bussard_Collectors

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_Tech_Bussard_Collectors:STVTechDrivenParamFunction_0'
    
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Bussard_Collectors.4
- Item 5:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_Tech_Bussard_Collectors

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

      - Item 1:
      
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Bussard_Collectors:STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Bussard_Collectors.0

      - Item 2:
      
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Bussard_Collectors:STVTechDrivenParamFunction_0.STVTechDrivenConstant_1'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Bussard_Collectors.1

      - Item 3:
      
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Bussard_Collectors:STVTechDrivenParamFunction_0.STVTechDrivenConstant_2'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Bussard_Collectors.2