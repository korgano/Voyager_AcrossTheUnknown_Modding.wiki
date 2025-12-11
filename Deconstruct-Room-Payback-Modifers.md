`DA_TechConfig_CommunicationJammer` controls the modifiers for room deconstruction payouts.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.5
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_DeconstructPayback:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_DeconstructPayback.5
  
    **Priority**: 1
- Item 2:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.8
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Offices.StreamlinedConstruction
- Item 3:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.5
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Offices.MaterialRecovery
- Item 4:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_DeconstructPayback

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_DeconstructPayback:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_DeconstructPayback.4
- Item 5:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_DeconstructPayback

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:
      
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_DeconstructPayback:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_DeconstructPayback.0
- Item 6:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_1

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:

      - Item 1:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_DeconstructPayback:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_DeconstructPayback.2

      - Item 2:
      
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_DeconstructPayback:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_DeconstructPayback.1
  
    **Priority**: 2