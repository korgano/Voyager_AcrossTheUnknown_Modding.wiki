`DA_ShuttleGlobalSettings` controls a variety of settings that apply to all shuttles. 

  **Type**: STVShuttleGlobalSettings

  **Name**: DA_ShuttleGlobalSettings

  **Class**: UScriptClass'STVShuttleGlobalSettings'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **StartingShuttles**:

        **ShuttleTypeTag**:
        
          **TagName**: None
      
        **Config**:
          ObjectName: STVShuttleConfig'DA_ShuttleConfig_Standard'
          ObjectPath: /Game/STVoyager/Shuttles/DA_ShuttleConfig_Standard.0
      
        **Status**: ESTVShuttleStatus::Ready
      
        **TimeToCompleteStatus**: 0
      
        **StatusProgress**: 0.0
      
        **bSelected**: False
  
**AvailableShuttles**:

      - Item 1:
        ObjectName: STVShuttleConfig'DA_ShuttleConfig_Standard'
        ObjectPath: /Game/STVoyager/Shuttles/DA_ShuttleConfig_Standard.0

      - Item 2:
        ObjectName: STVShuttleConfig'DA_ShuttleConfig_Dreadnought'
        ObjectPath: /Game/STVoyager/Shuttles/DA_ShuttleConfig_Dreadnought.0

      - Item 3:
        ObjectName: STVShuttleConfig'DA_ShuttleConfig_DeltaFlyer'
        ObjectPath: /Game/STVoyager/Shuttles/DA_ShuttleConfig_DeltaFlyer.0


| Type | Name | New Value | Required Tech Tag Name | Priority |
| - | - | - | - | - |
| STVTechDrivenConstant | STVTechDrivenConstant_0 | 2.0 | Tech.Engineering.Shuttlebay | 
| STVTechDrivenConstant | STVTechDrivenConstant_1 | 4.0 | Ability.Shuttlebay.Level2 | 1 |
| STVTechDrivenConstant | STVTechDrivenConstant_2 | 6.0 | Ability.Shuttlebay.Level3 | 2 |

| Type | Name | Multiplier | Required Tech Tag Name |
| - | - | - | - |
| STVTechDrivenMultiplier | STVTechDrivenMultiplier_0 | 1.25 | Tech.Engineering.Shuttlebay.BlastShutters |
| STVTechDrivenMultiplier | STVTechDrivenMultiplier_1 | 1.5 | Tech.Engineering.Shuttlebay.TetraburniumHull |