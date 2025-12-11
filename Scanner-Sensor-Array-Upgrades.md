`DA_TechConfig_Tech_Scanner_Sensor_Array` controls the modifiers for scanner and sensor array upgrades.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 0.35
  
    **RequiredTech**:
    
      TagName: Tech.Science.SensorArray.Level1
- Item 2:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 0.5
  
    **RequiredTech**:
    
      TagName: Tech.Science.SensorArray.Level2
- Item 3:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_2

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
      NewValue: 0.65
  
    **RequiredTech**:
    
      TagName: Tech.Science.SensorArray.Level3
- Item 4:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_Tech_Scanner_Sensor_Array

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_Tech_Scanner_Sensor_Array:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Scanner_Sensor_Array.4
- Item 5:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_Tech_Scanner_Sensor_Array

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Scanner_Sensor_Array:STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Scanner_Sensor_Array.0

      - Item 2:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Scanner_Sensor_Array:STVTechDrivenParamFunction_0.STVTechDrivenConstant_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Scanner_Sensor_Array.1

      - Item 3:
        ObjectName: STVTechDrivenConstant'DA_TechConfig_Tech_Scanner_Sensor_Array:STVTechDrivenParamFunction_0.STVTechDrivenConstant_2'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Tech_Scanner_Sensor_Array.2