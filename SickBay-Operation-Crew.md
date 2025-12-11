Data extracted from `DA_TechConfig_SickBay_OperationCrew`.

**NOTE:** It is unclear what this modifies. Appears to be a Borg related sickbay upgrade.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: -2.0
  
    **RequiredTech**:
    
      TagName: Tech.Crew.SickBay.BorgLaserScalpels
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_SickBay_OperationCrew

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_SickBay_OperationCrew:STVTechDrivenParamFunction_0'
    
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_SickBay_OperationCrew.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_SickBay_OperationCrew

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue
  
    **Params**:
      - Item 1:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_SickBay_OperationCrew:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_SickBay_OperationCrew.0