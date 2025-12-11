`DA_TechConfig_MessHall_ReplicatorFedCrew` controls morale modifiers for the mess hall.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_1

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Offset**: 1.0
  
    **RequiredTech**:
    
      TagName: Tech.Crew.MessHall.DeuteriumWasteReduction
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_MessHall_ReplicatorFedCrew

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_MessHall_ReplicatorFedCrew:STVTechDrivenParamFunction_0'
    
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MessHall_ReplicatorFedCrew.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_MessHall_ReplicatorFedCrew

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Mode**: ESTVTechDrivenParamFunctionType::CumulativeSimple
  
    **Params**:
      
        ObjectName: STVTechDrivenOffset'DA_TechConfig_MessHall_ReplicatorFedCrew:STVTechDrivenParamFunction_0.STVTechDrivenOffset_1'
      
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_MessHall_ReplicatorFedCrew.0