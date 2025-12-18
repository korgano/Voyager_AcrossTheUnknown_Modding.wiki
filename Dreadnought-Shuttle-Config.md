`DA_ShuttleConfig_Dreadnought` controls the stats and costs for the Dreadnought missile (once it is acquired).

- Item 1:

  **Type**: STVShuttleConfig

  **Name**: DA_ShuttleConfig_Dreadnought

  **Class**: UScriptClass'STVShuttleConfig'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **Name**:
    
      **Namespace**: 
    
      **Key**: 2C15DCE5493C71F8FF3D0B883EE6542B
    
      **SourceString**: Dreadnought
    
      **LocalizedString**: Dreadnought
  
    **Tag**:
    
      TagName: Ship.Shuttle.Dreadnought
  
    **Ability**:
    
      **Success**: 60
      **Survival**: 72
  
    **ConstructionCost**:
      
      - Item 1:
        **ResourceAmount**: 30
        **ResourceName**: Duranium
      
      - Item 2:
        **ResourceAmount**: 15
        **ResourceName**: Tritanium

      - Item 3:
        **ResourceAmount**: 3
        **ResourceName**: Dilithium
  
    **ConstructionTime**: 18
  
    **RequiredTech**:
    
      TagName: Tech.Engineering.Shuttlebay.Dreadnought