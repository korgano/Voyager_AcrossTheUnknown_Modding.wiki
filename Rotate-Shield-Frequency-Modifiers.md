`DA_TechConfig_RotateShieldFrequency` controls the various modifiers for shield upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 3.0
  
    **RequiredTech**:
    
      TagName: Tech.Combat.ShieldGenerator.RotateShieldFrequency
- Item 2:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 5.0
  
    **RequiredTech**:
    
      TagName: Tech.Combat.ShieldGenerator.PralorShieldTechnology
- Item 3:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_RotateShieldFrequency

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 0.0
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RotateShieldFrequency:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RotateShieldFrequency.3
- Item 4:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_RotateShieldFrequency

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_RotateShieldFrequency:STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RotateShieldFrequency.0

      - Item 2:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_RotateShieldFrequency:STVTechDrivenParamFunction_0.STVTechDrivenConstant_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RotateShieldFrequency.1