`DA_TechConfig_CombatCrewInjuryModifier` controls the modifier for injured crew men.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: -0.2
  
    **RequiredTech**:
    
      TagName: Tech.Combat.CombatRewards.EmergencyForceFields
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_CombatCrewInjuryModifier

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_CombatCrewInjuryModifier:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_CombatCrewInjuryModifier.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_CombatCrewInjuryModifier

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:

      - Item 1:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_CombatCrewInjuryModifier:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0' 
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_CombatCrewInjuryModifier.0