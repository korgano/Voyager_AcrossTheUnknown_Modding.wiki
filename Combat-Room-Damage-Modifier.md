`DA_TechConfig_CombatRoomDamageModifier` controls the modifier for Enhanced Structural Integrity Field.

Each item is a block of code as seen in Fmodel.

- Item 1:

  **Type**: STVTechDrivenOffset

  **Name**: STVTechDrivenOffset_0

  **Outer**: STVTechDrivenParamFunction_0

  **Class**: UScriptClass'STVTechDrivenOffset'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **Offset**: -0.05

    **RequiredTech**:

      TagName: Tech.Combat.CombatRewards.EnhancedStructuralIntegrityField

- Item 2:

  **Type**: STVTechDrivenParamAsset

  **Name**: DA_TechConfig_CombatRoomDamageModifier

  **Class**: UScriptClass'STVTechDrivenParamAsset'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **TechParams**:

      ObjectName: STVTechDrivenParamFunction'DA_TechConfig_CombatRoomDamageModifier:STVTechDrivenParamFunction_0'
      ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_CombatRoomDamageModifier.2

- Item 3:

  **Type**: STVTechDrivenParamFunction

  **Name**: STVTechDrivenParamFunction_0

  **Outer**: DA_TechConfig_CombatRoomDamageModifier

  **Class**: UScriptClass'STVTechDrivenParamFunction'

  **Flags**: RF_Public | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **Mode**: ESTVTechDrivenParamFunctionType::LowestValue

    **Params**:

        ObjectName: STVTechDrivenOffset'DA_TechConfig_CombatRoomDamageModifier:STVTechDrivenParamFunction_0.STVTechDrivenOffset_0'
        ObjectPath: /Game/STVoyager/ConstructionSideview/Data/DA_TechConfig_CombatRoomDamageModifier.0