`DA_TechConfig_RoomOperationTime` controls the various modifiers for rooms and general morale.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 1.15
  
    **RequiredTech**:
    
      TagName: Tech.Crew.Morale.MoraleStabilityProtocols
- Item 2:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 0.6875
  
    **RequiredTech**:
    
      TagName: Tech.Crew.Morale.InspiredWorkforce
- Item 3:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 0.625
  
    **RequiredTech**:
    
      TagName: Tech.Crew.Morale.SynergisticPerformanceBoost
- Item 4:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_2

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_2.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.11
- Item 5:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.85
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Offices.InterphasicCoilSpanner
- Item 6:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.6
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Offices.AdvancedIndustrialReplicator
- Item 7:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_3

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.12
- Item 8:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 1.2
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.13
  
    **RequiredTech**:
    
      TagName: Ability.Morale.Low
  
    **Priority**: 2
- Item 9:

  **Type**: STVTechDrivenMultiplier

  **Name**: STVTechDrivenMultiplier_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenMultiplier'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Multiplier**: 0.75
  
    **bMultiplierModifiedByFunction**: True
  
    **Function**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.14
  
    **RequiredTech**:
    
      TagName: Ability.Morale.High
  
    **Priority**: 1
- Item 10:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_RoomOperationTime

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.10
- Item 11:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_RoomOperationTime

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:
    
      - Item 1:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_2'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.3

      - Item 2:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.6
- Item 12:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_2

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_2.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.4

      - Item 2:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_2.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.5
- Item 13:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_3

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::HighestPriority
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.7

      - Item 2:
        ObjectName: STVTechDrivenMultiplier'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.8
- Item 14:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_0

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:
      
        ObjectName: STVTechDrivenConstant'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_0.STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.0
- Item 15:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: STVTechDrivenMultiplier_1

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.1

      - Item 2:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_RoomOperationTime:STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_3.STVTechDrivenParamFunction_0.STVTechDrivenMultiplier_1.STVTechDrivenParamFunction_0.STVTechDrivenConstant_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_RoomOperationTime.2