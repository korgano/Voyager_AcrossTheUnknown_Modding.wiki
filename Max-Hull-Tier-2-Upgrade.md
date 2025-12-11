`DA_TechConfig_MaxHullTier2` controls the durability modifiers for hull upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 100.0
  
    **bOffsetModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_MaxHullTier2:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MaxHullTier2.4
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Hull.Reinforcement.StructuralIntegrity
- Item 2:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 50.0
  
    **RequiredTech**:
    
      TagName: Tech.Borg.BorgArmorModule
- Item 3:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_MaxHullTier2

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_MaxHullTier2:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MaxHullTier2.3
- Item 4:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_MaxHullTier2

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

        ObjectName: STVTechDrivenOffset'DA_TechConfig_MaxHullTier2:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MaxHullTier2.0
- Item 5:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenOffset_0

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_MaxHullTier2:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0.STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MaxHullTier2.1