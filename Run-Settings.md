`DT_GenerationParameters` controls how each run of Voyager - Across the Unknown is setup.

**NOTE:** `Sector1_Caretaker` is the initial Delta Quadrant sector.

- Item 1:

  **Type**: DataTable

  **Name**: DT_GenerationParameters

  **Class**: UScriptClass'DataTable'

  **Flags**: RF_Public | RF_Standalone | RF_Transactional | RF_WasLoaded | RF_LoadCompleted

  **Properties**:
  
    **RowStruct**:
    
      ObjectName: Class'STVGenerationParameters'
      ObjectP: /Script/STVoyager

  **Rows**:
  
    **Sector0_Caretaker_1**:
    
      **MinSolarSystems**: 2
    
      **MaxSolarSystems**: 2
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 160000.0
    
      **YDistanceSolarSystemRectangle**: 400000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 2000

        - Item 2:
          Key: Food
          Value: 700

        - Item 3:
          Key: Duranium
          Value: 250

        - Item 4:
          Key: Tritanium
          Value: 50
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 300
            max: 800

        - Item 2:
          Key: Food
          Value:
            min: 250
            max: 600

        - Item 3:
          Key: Duranium
          Value:
            min: 50
            max: 200

        - Item 4:
          Key: Tritanium
          Value:
            min: 25
            max: 100
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:
      
      **CustomLocationProperties**:

      **BlockedResources**:
    
      **PoIQuestLines**:
    
      **PoIFallbackQuestLineClass**: None
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassDataCaretaker1.DA_CelestialBodyClassDataCaretaker1
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector1_Caretaker**:
    
      **MinSolarSystems**: 3
    
      **MaxSolarSystems**: 3
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 11500

        - Item 2:
          Key: Food
          Value: 0

        - Item 3:
          Key: Duranium
          Value: 702

        - Item 4:
          Key: Tritanium
          Value: 40

        - Item 5:
          Key: Dilithium
          Value: 0
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 550
            max: 750

        - Item 2:
          Key: Food
          Value:
            min: 350
            max: 600

        - Item 3:
          Key: Duranium
          Value:
            min: 45
            max: 72

        - Item 4:
          Key: Tritanium
          Value:
            min: 40
            max: 80

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipssProperties'DA_ShipPOI_TalaxianBaxialFreighter'
        
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_TalaxianBaxialFreighter.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

        - Item 1:
          Key: 1
          Value:
          
            **ResourceNames**:
              - Tritanium

        - Item 2:
          Key: 0
          Value:
          
            **ResourceNames**:
              - Tritanium
    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_SmallDebrisField.BPQL_POI_Tutorial_SmallDebrisField_C'
        
          Value: 10

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_LostSpaceship.BPQL_POI_Tutorial_LostSpaceship_C'
        
          Value: 7

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_AsteroidField.BPQL_POI_Tutorial_AsteroidField_C'
        
          Value: 10

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_AbandonedMiningStation.BPQL_POI_Tutorial_AbandonedMiningStation_C'
        
          Value: 5

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_AbandonedVessel.BPQL_POI_Tutorial_AbandonedVessel_C'
        
          Value: 10

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_DeuteriumCloud.BPQL_POI_Tutorial_DeuteriumCloud_C'
        
          Value: 10

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_Tutorial_GasGiant.BPQL_POI_Tutorial_GasGiant_C'
        
          Value: 10
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector2_StateofFlux**:
    
      **MinSolarSystems**: 3
    
      **MaxSolarSystems**: 3
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 7125

        - Item 2:
          Key: Food
          Value: 1680

        - Item 3:
          Key: Duranium
          Value: 780

        - Item 4:
          Key: Tritanium
          Value: 234

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 500
            max: 800

        - Item 2:
          Key: Food
          Value:
            min: 400
            max: 640

        - Item 3:
          Key: Duranium
          Value:
            min: 50
            max: 80

        - Item 4:
          Key: Tritanium
          Value:
            min: 40
            max: 64

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonCarrier'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonCarrier.0

        - Item 5:        
          ObjectName: STVShipssProperties'DA_ShipPOI_TalaxianBaxialFreighter'
        
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_TalaxianBaxialFreighter.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

        - Item 1:
          Key: 0
          Value:
          
            **ResourceNames**:
              - Food
    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector3_Maneuvers**:
    
      **MinSolarSystems**: 5
    
      **MaxSolarSystems**: 5
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 11188

        - Item 2:
          Key: Food
          Value: 2883

        - Item 3:
          Key: Duranium
          Value: 1430

        - Item 4:
          Key: Tritanium
          Value: 439

        - Item 5:
          Key: Dilithium
          Value: 38
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 550
            max: 880

        - Item 2:
          Key: Food
          Value:
            min: 425
            max: 680

        - Item 3:
          Key: Duranium
          Value:
            min: 55
            max: 88

        - Item 4:
          Key: Tritanium
          Value:
            min: 45
            max: 72

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonCarrier'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonCarrier.0

        - Item 5:        
          ObjectName: STVShipssProperties'DA_ShipPOI_TalaxianBaxialFreighter'
        
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_TalaxianBaxialFreighter.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector4_Alliances**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 10800

        - Item 2:
          Key: Food
          Value: 2460

        - Item 3:
          Key: Duranium
          Value: 1092

        - Item 4:
          Key: Tritanium
          Value: 520

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 600
            max: 960

        - Item 2:
          Key: Food
          Value:
            min: 450
            max: 720

        - Item 3:
          Key: Duranium
          Value:
            min: 60
            max: 96

        - Item 4:
          Key: Tritanium
          Value:
            min: 50
            max: 80

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonCarrier'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonCarrier.0

        - Item 5:        
          ObjectName: STVShipssProperties'DA_ShipPOI_TalaxianBaxialFreighter'
        
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_TalaxianBaxialFreighter.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CorneredTrabe.BPQL_POI_CorneredTrabe_C'
        
          Value: 5
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector5_Loyalties**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 11450

        - Item 2:
          Key: Food
          Value: 2590

        - Item 3:
          Key: Duranium
          Value: 1183

        - Item 4:
          Key: Tritanium
          Value: 572

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 650
            max: 1040

        - Item 2:
          Key: Food
          Value:
            min: 475
            max: 760

        - Item 3:
          Key: Duranium
          Value:
            min: 65
            max: 104

        - Item 4:
          Key: Tritanium
          Value:
            min: 55
            max: 88

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonCarrier'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonCarrier.0

        - Item 5:        
          ObjectName: STVShipssProperties'DA_ShipPOI_TalaxianBaxialFreighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_TalaxianBaxialFreighter.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CorneredTrabe.BPQL_POI_CorneredTrabe_C'
        
          Value: 5
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector6_Scorpion**:
    
      **MinSolarSystems**: 8
    
      **MaxSolarSystems**: 8
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 120000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 17400

        - Item 2:
          Key: Food
          Value: 2720

        - Item 3:
          Key: Duranium
          Value: 1820

        - Item 4:
          Key: Tritanium
          Value: 780

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 700
            max: 1120

        - Item 2:
          Key: Food
          Value:
            min: 500
            max: 800

        - Item 3:
          Key: Duranium
          Value:
            min: 70
            max: 112

        - Item 4:
          Key: Tritanium
          Value:
            min: 60
            max: 96

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector7_OldFriendsNewEnemies**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 13500

        - Item 2:
          Key: Food
          Value: 1485

        - Item 3:
          Key: Duranium
          Value: 1365

        - Item 4:
          Key: Tritanium
          Value: 845

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 750
            max: 1200

        - Item 2:
          Key: Food
          Value:
            min: 525
            max: 840

        - Item 3:
          Key: Duranium
          Value:
            min: 75
            max: 120

        - Item 4:
          Key: Tritanium
          Value:
            min: 65
            max: 104

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_HirogenHunterShip'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_HirogenHunterShip.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector8_TomorrowIsYesterday**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 14900

        - Item 2:
          Key: Food
          Value: 1550

        - Item 3:
          Key: Duranium
          Value: 1456

        - Item 4:
          Key: Tritanium
          Value: 910

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 800
            max: 1280

        - Item 2:
          Key: Food
          Value:
            min: 550
            max: 880

        - Item 3:
          Key: Duranium
          Value:
            min: 80
            max: 128

        - Item 4:
          Key: Tritanium
          Value:
            min: 70
            max: 112

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_MalonExportVessel'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_MalonExportVessel.0

        - Item 5:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_HirogenHunterShip'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_HirogenHunterShip.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector9_DarkFrontier**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 129503088
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 15550

        - Item 2:
          Key: Food
          Value: 1615

        - Item 3:
          Key: Duranium
          Value: 1547

        - Item 4:
          Key: Tritanium
          Value: 975

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 850
            max: 1360

        - Item 2:
          Key: Food
          Value:
            min: 575
            max: 920

        - Item 3:
          Key: Duranium
          Value:
            min: 85
            max: 136

        - Item 4:
          Key: Tritanium
          Value:
            min: 75
            max: 120

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_HazariStarship'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_HazariStarship.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 4:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector10_Equinox**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 16950

        - Item 2:
          Key: Food
          Value: 1680

        - Item 3:
          Key: Duranium
          Value: 1638

        - Item 4:
          Key: Tritanium
          Value: 1040

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 900
            max: 1440

        - Item 2:
          Key: Food
          Value:
            min: 600
            max: 960

        - Item 3:
          Key: Duranium
          Value:
            min: 90
            max: 144

        - Item 4:
          Key: Tritanium
          Value:
            min: 80
            max: 128

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector11_Uprising**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 17600

        - Item 2:
          Key: Food
          Value: 1745

        - Item 3:
          Key: Duranium
          Value: 1729

        - Item 4:
          Key: Tritanium
          Value: 1105

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 950
            max: 1520

        - Item 2:
          Key: Food
          Value:
            min: 625
            max: 1000

        - Item 3:
          Key: Duranium
          Value:
            min: 95
            max: 152

        - Item 4:
          Key: Tritanium
          Value:
            min: 85
            max: 136

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **Sector12_Endgame**:
    
      **MinSolarSystems**: 4
    
      **MaxSolarSystems**: 4
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 150000.0
    
      **YDistanceSolarSystemRectangle**: 300000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 18250

        - Item 2:
          Key: Food
          Value: 1810

        - Item 3:
          Key: Duranium
          Value: 1820

        - Item 4:
          Key: Tritanium
          Value: 1170

        - Item 5:
          Key: Dilithium
          Value: 30
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 1000
            max: 1600

        - Item 2:
          Key: Food
          Value:
            min: 650
            max: 1040

        - Item 3:
          Key: Duranium
          Value:
            min: 100
            max: 160

        - Item 4:
          Key: Tritanium
          Value:
            min: 90
            max: 144

        - Item 5:
          Key: Dilithium
          Value:
            min: 5
            max: 10
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgCube'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgCube.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgSphere'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgSphere.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_BorgProbe'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_BorgProbe.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_AsteroidField.DA_CustomPOI_Generic_AsteroidField
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_DebrisField.DA_CustomPOI_Generic_DebrisField
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_InterstellarCloud.DA_CustomPOI_Generic_InterstellarCloud
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_SpaceStation.DA_CustomPOI_Generic_SpaceStation
          SubPathString: 

        - Item 6:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_ShipWreck.DA_CustomPOI_Generic_ShipWreck
          SubPathString: 
    
      **BlockedResources**:

    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 8

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 8

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 12

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 5

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 15

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 20

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 5

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystallineMoon.BPQL_POI_CrystallineMoon_C'
        
          Value: 5

        - Item 12:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SmallDebrisField.BPQL_POI_SmallDebrisField_C'
        
          Value: 15

        - Item 13:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DeuteriumCloud.BPQL_POI_DeuteriumCloud_C'
        
          Value: 20

        - Item 14:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AsteroidField.BPQL_POI_AsteroidField_C'
        
          Value: 15

        - Item 15:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/NonRurcePOI/BPQL_POI_FallingStation.BPQL_POI_FallingStation_C'
        
          Value: 4

        - Item 16:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BountifulHarvest.BPQL_POI_BountifulHarvest_C'
        
          Value: 4

        - Item 17:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ToxicJunkyard.BPQL_POI_ToxicJunkyard_C'
        
          Value: 4

        - Item 18:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GlacialAnomaly.BPQL_POI_GlacialAnomaly_C'
        
          Value: 8

        - Item 19:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DormantBorgVessel.BPQL_POI_DormantBorgVessel_C'
        
          Value: 8

        - Item 20:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_SeveredHullSection.BPQL_POI_SeveredHullSection_C'
        
          Value: 7

        - Item 21:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AssimilatedPlanet.BPQL_POI_AssimilatedPlanet_C'
        
          Value: 7

        - Item 22:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrashedBorgProbe.BPQL_POI_CrashedBorgProbe_C'
        
          Value: 6

        - Item 23:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CrystalCaves.BPQL_POI_CrystalCaves_C'
        
          Value: 5

        - Item 24:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_FrozeBorgSphere.BPQL_POI_FrozeBorgSphere_C'
        
          Value: 6

        - Item 25:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_BorgAffectedWildlife.BPQL_POI_BorgAffectedWildlife_C'
        
          Value: 7

        - Item 26:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedSpaceStation.BPQL_POI_AbandonedSpaceStation_C'
        
          Value: 10

        - Item 27:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1
    
      **PoIFallbackQuestLineClass**:
      
        ObjectName: BlueprintGeneratedClass'BPQL_POI_FallbackPOI_C'
        ObjectPath: /Game/STVoyager/Questlines/PoI/GeneralPOI/BPQL_POI_FallbackPOI.0
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **TesttestSector**:
    
      **MinSolarSystems**: 3
    
      **MaxSolarSystems**: 3
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 160000.0
    
      **YDistanceSolarSystemRectangle**: 400000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

        - Item 1:
          Key: Deuterium
          Value: 3000

        - Item 2:
          Key: Food
          Value: 1624

        - Item 3:
          Key: Duranium
          Value: 619

        - Item 4:
          Key: Tritanium
          Value: 256
    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 300
            max: 600

        - Item 2:
          Key: Food
          Value:
            min: 200
            max: 400

        - Item 3:
          Key: Duranium
          Value:
            min: 50
            max: 150

        - Item 4:
          Key: Tritanium
          Value:
            min: 25
            max: 100
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 
    
      **BlockedResources**:

        - Item 1:
          Key: 0
          Value:
          
            **ResourceNames**:
              - Food
    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 0

        - Item 2:
          Key: 0
          Value: 0

        - Item 3:
          Key: 0
          Value: 0

        - Item 4:
          Key: 0
          Value: 0

        - Item 5:
          Key: 0
          Value: 0

        - Item 6:
          Key: 0
          Value: 0
    
      **PoIFallbackQuestLineClass**: None
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **TESTSector_Combat**:
    
      **MinSolarSystems**: 3
    
      **MaxSolarSystems**: 3
    
      **MaxDistanceSolarSystem**: 100000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 100000.0
    
      **XDistanceSolarSystemRectangle**: 160000.0
    
      **YDistanceSolarSystemRectangle**: 400000.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 300
            max: 450

        - Item 2:
          Key: Food
          Value:
            min: 2000
            max: 3000

        - Item 3:
          Key: Duranium
          Value:
            min: 50
            max: 75

        - Item 4:
          Key: Tritanium
          Value:
            min: 30
            max: 45
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_RepairStation.DA_CustomPOI_Generic_RepairStation
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_RepairStation.DA_CustomPOI_Generic_RepairStation
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_TradingStation.DA_CustomPOI_Generic_TradingStation
          SubPathString: 
    
      **BlockedResources**:

        - Item 1:
          Key: 0
          Value:
          
            **ResourceNames**:
              - Food
    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 10

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 10

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 10

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 10

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 10

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 10

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10
    
      **PoIFallbackQuestLineClass**: None
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True
  
    **TESTSector_AwayMission**:
    
      **MinSolarSystems**: 8
    
      **MaxSolarSystems**: 8
    
      **MaxDistanceSolarSystem**: 80000.0
    
      **MaxZDistanceSolarSystem**: 0.0
    
      **MinDistanceBetweenSolarSystems**: 80000.0
    
      **XDistanceSolarSystemRectangle**: 80000.0
    
      **YDistanceSolarSystemRectangle**: 0.0
    
      **LocationGenerationType**: ESTVLocationGenerationTypes::Cube
    
      **PlanetBlockAngle**: 100.0
    
      **BlockedRings**: 3
    
      **SectorSeed**: 10
    
      **TotalResources**:

    
      **ResourceIntervals**:

        - Item 1:
          Key: Deuterium
          Value:
            min: 1000
            max: 1000

        - Item 2:
          Key: Food
          Value:
            min: 2000
            max: 3000

        - Item 3:
          Key: Duranium
          Value:
            min: 100
            max: 100

        - Item 4:
          Key: Tritanium
          Value:
            min: 100
            max: 100
    
      **SystemSchematicsHandle**:
      
        **DataTable**:        
          ObjectName: DataTable'DT_SolarSystemSchematics'
          ObjectPath: /Game/STVoyager/JourneyGenerator/DT_SolarSystemSchematics.0
      
        **RowName**: NewRow
    
      **ShipClassProperties**:

        - Item 1:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonFighter'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonFighter.0

        - Item 2:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_KazonRaider'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_KazonRaider.0

        - Item 3:        
          ObjectName: STVShipClassProperties'DA_ShipPOI_VidiianInterceptor'
          ObjectPath: /Game/STVoyager/JourneyGenerator/Data/Ships/DA_ShipPOI_VidiianInterceptor.0
    
      **CustomLocationProperties**:

        - Item 1:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 2:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_Asteroid.DA_CustomPOI_Generic_Asteroid
          SubPathString: 

        - Item 3:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_RepairStation.DA_CustomPOI_Generic_RepairStation
          SubPathString: 

        - Item 4:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_RepairStation.DA_CustomPOI_Generic_RepairStation
          SubPathString: 

        - Item 5:        
          AssetPathName: /Game/STVoyager/JourneyGenerator/Data/CustomPOILocations/DA_CustomPOI_Generic_TradingStation.DA_CustomPOI_Generic_TradingStation
          SubPathString: 
    
      **BlockedResources**:

        - Item 1:
          Key: 0
          Value:
          
            **ResourceNames**:
              - Food
    
      **PoIQuestLines**:

        - Item 1:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedMiningStation.BPQL_POI_AbandonedMiningStation_C'
        
          Value: 10

        - Item 2:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedStructure.BPQL_POI_AbandonedStructure_C'
        
          Value: 10

        - Item 3:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_AbandonedVessel.BPQL_POI_AbandonedVessel_C'
        
          Value: 10

        - Item 4:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_CosmicJunkyard.BPQL_POI_CosmicJunkyard_C'
        
          Value: 10

        - Item 5:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/CombOI/BPQL_POI_DistressSignal_Ambush.BPQL_POI_DistressSignal_Ambush_C'
        
          Value: 1

        - Item 6:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_DistressSignal_LifeSupport.BPQL_POI_DistressSignal_LifeSupport_C'
        
          Value: 10

        - Item 7:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_EcoZonePlanet.BPQL_POI_EcoZonePlanet_C'
        
          Value: 10

        - Item 8:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_GasGiant.BPQL_POI_GasGiant_C'
        
          Value: 10

        - Item 9:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_PoI_LostSpaceship.BPQL_PoI_LostSpaceship_C'
        
          Value: 10

        - Item 10:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_StarShipDebris.BPQL_POI_StarShipDebris_C'
        
          Value: 10

        - Item 11:
          y: BlueprintGeneratedClass'/Game/STVoyager/Questlines/PoI/GenePOI/BPQL_POI_ShipWreckage.BPQL_POI_ShipWreckage_C'
        
          Value: 10
    
      **PoIFallbackQuestLineClass**: None
    
      **PlayerShipBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorVoyager.BP_SectorVoyager_C
        SubPathString: 
    
      **PlayerPawnBP**:
      
        ObjectName: BlueprintGeneratedClass'BP_SectorPawn_C'
        ObjectPath: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SectorPawn.0
    
      **GalaxyBackdropBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STV_GalaxyBackdrop.BP_STV_GalaxyBackdrop_C
        SubPathString: 
    
      **OrbitRingBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVOrbitRing.BP_STVOrbitRing_C
        SubPathString: 
    
      **ShipPoiBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVShipPOI.BP_STVShipPOI_C
        SubPathString: 
    
      **AsteroidBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVAsteroid.BP_STVAsteroid_C
        SubPathString: 
    
      **SkeletalMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_SkeletalMeshLocation.BP_SkeletalMeshLocation_C
        SubPathString: 
    
      **StaticMeshBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_StaticMeshLocation.BP_StaticMeshLocation_C
        SubPathString: 
    
      **ParticleBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_ParticleLocation.BP_ParticleLocation_C
        SubPathString: 
    
      **SectorBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSector.BP_STVSector_C
        SubPathString: 
    
      **SolarSystemBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVSolarSystem.BP_STVSolarSystem_C
        SubPathString: 
    
      **MoonBP**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/Blueprints/BP_STVMoon.BP_STVMoon_C
        SubPathString: 
    
      **CelestialBodyClassData**:
      
        AssetPathName: /Game/STVoyager/JourneyGenerator/DA_CelestialBodyClassData.DA_CelestialBodyClassData
        SubPathString: 
    
      **bDebugLinesVisible**: False
    
      **bApplyRandomShipRotation**: True