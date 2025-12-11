`DA_TechConfig_ScienceLaboratory` controls the modifiers for Science Laboratory upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 0.85
  
    **RequiredTech**:
    
      TagName: Tech.Crew.Morale.MoraleStabilityProtocols
- Item 2:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 1.3125
  
    **RequiredTech**:

      TagName: Tech.Crew.Morale.InspiredWorkforce
- Item 3:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 1.375
  
    **RequiredTech**:

      TagName: Tech.Crew.Morale.SynergisticPerformanceBoost

- Item 4:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:

      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.10
- Item 5:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.8
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.11
  
    **RequiredTech**:
      TagName: Ability.Morale.Low
  
    **Priority**: 1

- Item 6:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 1.25
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.12
  
    **RequiredTech**:

      TagName: Ability.Morale.High
- Item 7:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.25
  
    **RequiredTech**:

      TagName: Tech.Science.ScienceLab.AdvancedNeutronMicroscope
- Item 8:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.25
  
    **RequiredTech**:

      TagName: Tech.Science.ScienceLab.ScientificMilestone
- Item 9:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_ScienceLaboratory

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 0.0
  
    **TechParams**:

      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.9
- Item 10:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_ScienceLaboratory

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.6

      - Item 2:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.7

      - Item 3:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.3
- Item 11:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_1

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::HighestPriority
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.4

      - Item 2:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.5
- Item 12:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_0

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

        ObjectName: STVTechDrivenConstant'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0.STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.0
- Item 13:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_1

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.1

      - Item 2:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_ScienceLaboratory:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenConstant_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_ScienceLaboratory.2