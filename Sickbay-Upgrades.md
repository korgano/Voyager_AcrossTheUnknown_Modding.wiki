`DA_TechConfig_Sickbay` controls the modifiers for Sickbay upgrades.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.15
  
    **RequiredTech**:
    
      TagName: Tech.Crew.SickBay.NucleogenicBiobed
- Item 2:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.25
  
    **RequiredTech**:
    
      TagName: Tech.Crew.SickBay.ExobiologyMedicine
- Item 3:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_2

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 0.25
  
    **RequiredTech**:
    
      TagName: Tech.Crew.SickBay.VidiianSurgicalDevice
- Item 4:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_Sickbay

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 0.0
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_Sickbay:STVTechDrivenParamFunction_0'
    
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Sickbay.4
- Item 5:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_Sickbay

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:

      - Item 1:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_Sickbay:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Sickbay.0

      - Item 2:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_Sickbay:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Sickbay.1

      - Item 3:
        ObjectName: STVTechDrivenOffset'DA_TechConfig_Sickbay:STVTechDrivenParamFunction_0.STVTechDrivenOffset_2'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_Sickbay.2