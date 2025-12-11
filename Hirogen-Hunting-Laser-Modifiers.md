`DA_TechConfig_HirogenHuntingLaser` controls the modifiers for the Hirogen Hunting Laser phaser upgrade.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenConstant

  **Name**: STVTechDrivenConstant_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenConstant'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **NewValue**: 4.0
  
    **RequiredTech**:
    
      TagName: Tech.Combat.PhaserArray.HirogenHuntingLaser
- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_HirogenHuntingLaser

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **DefaultInputValue**: 0.0
  
    **TechParams**:
    
      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_HirogenHuntingLaser:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HirogenHuntingLaser.2
- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_HirogenHuntingLaser

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Params**:
      - Item 1:
      
        ObjectName: STVTechDrivenConstant'DA_TechConfig_HirogenHuntingLaser:STVTechDrivenParamFunction_0.STVTechDrivenConstant_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_HirogenHuntingLaser.0