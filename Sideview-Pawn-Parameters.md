`DA_SideviewPawnParameters` controls various aspects of how the Voyager MSD functions.

- Item 1:

  **Type**: STVSideviewPawnParameters

  **Name**: DA_SideviewPawnParameters

  **Class**: UScriptClass'STVSideviewPawnParameters'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:

    **ShipManagementInputMap**:

      ObjectName: GXInputMapsData'IMD_ShipManagement'
      ObjectPath: /Game/STVoyager/Input/IMD_ShipManagement.0

    **ConstructionModeInputMap**:

      ObjectName: GXInputMapsData'IMD_ShipManagement_Construction'
      ObjectPath: /Game/STVoyager/Input/IMD_ShipManagement_Construction.0

    **MoveUpAction**:

      ObjectName: STVInputAction'IA_LookUp'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_LookUp.0

    **MoveRightAction**:

      ObjectName: STVInputAction'IA_TurnRight'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_TurnRight.0
    **ZoomAction**:

      ObjectName: STVInputAction'IA_Zoom'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_Zoom.0
    **SelectAction**:

      ObjectName: STVInputAction'IA_Select'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_Select.1
    **DragCameraAction**:

      ObjectName: STVInputAction'IA_DragCamera'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_DragCamera.1
    **DragCameraMoveAction**:

      ObjectName: STVInputAction'IA_DragCameraMove'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_DragCameraMove.1
    **ToggleConstructionModeAction**:

      ObjectName: STVInputAction'IA_ToggleConstructionMode'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_ToggleConstructionMode.0
    **DebugAdvanceCyclesAction**:

      ObjectName: STVInputAction'IA_DebugSideviewAdvanceCycles'
      ObjectPath: /Game/STVoyager/Input/InputActions/IA_DebugSideviewAdvanceCycles.0
    **OpenRadialMenuAction**:

      ObjectName: STVInputAction'IA_SideView_OpenRadialMenu'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_OpenRadialMenu.1
    **PauseBuildingAction**:

      ObjectName: STVInputAction'IA_SideView_PauseBuildingInputAction'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_PauseBuildingInputAction.1
    **UnPauseBuildingAction**:

      ObjectName: STVInputAction'IA_SideView_UnPauseBuildingInputAction'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_UnPauseBuildingInputAction.1
    **TogglePower**:

      ObjectName: STVInputAction'IA_SideView_ExecuteRoomSpecific'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_ExecuteRoomSpecific.1
    **ClearRuinAction**:

      ObjectName: STVInputAction'IA_SideView_ClearRuin'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_ClearRuin.1
    **RepairRoomAction**:

      ObjectName: STVInputAction'IA_SideView_RepairRoom'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_RepairRoom.1
    **UpgradeRoomAction**:

      ObjectName: STVInputAction'IA_SideView_UpgradeRoom'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_UpgradeRoom.1
    **DemolishRoomAction**:

      ObjectName: STVInputAction'IA_SideView_DemolishRoom'
      ObjectPath: /Game/STVoyager/Input/InputActions/Sideview/IA_SideView_DemolishRoom.1

    **DragSpeed**: 50000.0

    **MoveRightScalar**: 2.0

    **MoveUpScalar**: 2.0

    **ZoomInputThreshold**: 1.75