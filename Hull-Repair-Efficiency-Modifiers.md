`DA_TechConfig_HullRepairEfficiency` controls the duration modifiers for hull repairs.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 2.0
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Hull.HullRepairEfficiency1
- Item 2:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 3.0
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Hull.HullRepairEfficiency2
- Item 3:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_HullRepairEfficiency

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 5.0
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_HullRepairEfficiency:STVTechDrivenParamFunction_0'
    
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HullRepairEfficiency.3
- Item 4:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_HullRepairEfficiency

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_HullRepairEfficiency:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HullRepairEfficiency.0

      - Item 2:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_HullRepairEfficiency:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HullRepairEfficiency.1