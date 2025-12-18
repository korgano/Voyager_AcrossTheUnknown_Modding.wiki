`TechTree_Engineering` controls the unlock costs(?) and durations for engineering related technologies and rooms.

# Sheet: Tiers

| TagName | Tier | TierSlot | Cost_SciencePoints | Cost_Dilithium | Cost_Tritanium | TimeToComplete | bForceHidden | bForceAlreadyUnlocked | bImportant | bUnlocksFeature |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tech.Engineering.Tiers.0 | 0 | -1 | 0 | 0 | 0 | 0 | False | False | False | False |
| Tech.Engineering.Tiers.1 | 1 | -1 | 0 | 0 | 0 | 0 | False | True | False | False |
| Tech.Engineering.Tiers.2 | 2 | -1 | 60 | 6 | 0 | 4 | False | False | False | False |
| Tech.Engineering.Tiers.3 | 3 | -1 | 90 | 8 | 25 | 6 | False | False | False | False |
| Tech.Engineering.Tiers.4 | 4 | -1 | 120 | 10 | 50 | 8 | False | False | False | False |
| Tech.Engineering.Tiers.5 | 5 | -1 | 150 | 15 | 75 | 10 | False | False | False | False |


# Sheet: Techs

<!-- Complex table converted to HTML for better structure preservation -->
<table border="1" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TagName</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tier</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TierSlot</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">PrecursorTechs</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Cost_SciencePoints</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TimeToComplete</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">bForceHidden</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">bForceAlreadyUnlocked</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">bImportant</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">bUnlocksFeature</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Name</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Description</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">IntegerDescriptionArgs</th>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0CC19E1E40BF275081E9EDBBB026296C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">The Warp Core has different power levels. The higher the power level the more energy it produces and the higher the Deuterium consumption is. Excess energy is lost!<br><br>The lowest level is grey mode which only provides a small amount of energy but has no Deuterium consumption.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main.Plating</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">82173B364E883C4A829644A9A1B36501</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces damage by -{Bonus}% when warp core suffers damage.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main.WarpFieldDiagnostics</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">473F921C475AFB7734998EB7D426F446</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases repair rate of warp core by +{NewRate} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">NewRate:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main.WarpCoreEfficiency1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2CF220D6440027EC53B14A9C0C7351FC</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Improved Deuterium to Energy conversion.<br>{Cost} Deuterium now provides {Gain} Energy.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Cost:1;Gain:6</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main.EquinoxAntimetterInjector</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4143CAD34B689EFE73950D87C0153B12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Grey-mode now provides {NewValue} energy instead of {OldValue}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">NewValue:50;OldValue:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.LifeSupport.Auxiliary</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">22</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B095B77E412D7D01AB8F948CA91154EF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Supplies a deck with energy if the main life support is damaged.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.LifeSupport.EnvironmentalControl</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5C8E2B5D423F32EC1A730AA9E0EB4C06</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces energy cost for all life supports by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8F64C9634586FCBD111997BB62AA6601</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Provides up to {Teams} Work Team. Work Teams are required to perform repairs and construction onboard Voyager.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Teams:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0D3ED0A8478E9239EB09B0B88882AB8B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Now provides up to {Teams} Work Teams.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Teams:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.PlasmaTorch</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C8A1937B49893E607AD72B90887DCBE3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Clearing ruined rooms gives +{Bonus}% more resources.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.InterphasicCoilSpanner</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BD2A0E7A4818637E369DBA9837EB8BE4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces initial building, upgrading and repair times by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.MaterialRecovery</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9FE78F3F46F66F9A04B444918F7B0B16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Deconstructing buildings now returns all resources.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.StreamlinedConstruction</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">78A169C74AFF0D455167E79B153CDF02</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces initial building, upgrading and repair costs by -20%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Offices.AdvancedIndustrialReplicator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4D9858544B1BA4F1A483F9981D36D8B1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Further reduces initial building, upgrading and repair times by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BD79DF0C46DAA48F6D63F2AA4879125C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">The hull integrity represents structural integrity of the starship. <br>When it reaches 0, the U.S.S. Voyager is destroyed and the game is over.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.AblativeArmor</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">200</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7C08B3144A80EC9DF33050BEC633CA22</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces the damage the hull takes by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.Reinforcement</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">AED655204CD1BAD3481BE6AF5F38B600</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases maximum Hull Integrity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.OptimizedHullRepair</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">885235C14EA32A863133DC9D70256DEA</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Decreases hull repair cost for each work team by -{Bonus} Duranium per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.Reinforcement.StructuralIntegrity</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A451D6EE45F7AB9349C299A4F5B4E2DE</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases maximum Hull Integrity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.Reinforcement.BorgArmor</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1DDF63BD4C28FE0D50A7D4A02CE197BF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases maximum Hull Integrity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:100</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.Reinforcement.HardenedDuraniumArmor</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3232594048EF9E63C384C4A8A97F0A32</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases maximum Hull Integrity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:150</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.Reinforcement.ImpenetrableHullPlating</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">59436EE04A75D7F3219723B3AF6E97F8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases maximum Hull Integrity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:200</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.HullRepairEfficiency1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B44B5EB84667730A6F42AEB45D52CAA6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases hull repair for each work team by +{Bonus} Hull Integrity per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.ReactiveArmor</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E030E6B247C2FFB7EABBA5AB7122C984</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the damage the hull takes by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Storage.Compartment.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B3C88F0C4B9BC93CC2AD808A87EE9C08</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases storage capacity for all resources by +{Bonus}%.<br><br>Deuterium +{Deuterium}<br>Food +{Food}<br>Duranium +{Duranium}<br>Tritanium +{Tritanium}</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Deuterium:750;Food:750;Duranium:75;Tritanium:75;Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Storage.CargoBay</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F330AE8844ECC580CC198AA6F5411101</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Advanced storage facility that massively increases the storage capacity for a chosen resource.<br><br>Deuterium +{Deuterium}<br>Food +{Food}<br>Duranium +{Duranium}<br>Tritanium +{Tritanium}</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Deuterium:3000;Food:3000;Duranium:300;Tritanium:300</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Storage.Dynamic</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BA7AB9B9475F55F0032DBC86197B4C7E</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Decreases energy cost of Cargo Bays &amp; Large Cargo Bays by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Storage.CargoBay.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B580D5CD45A0A7951F55F1B08CD7C8F6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases storage capacity for all resources by +{Bonus}%.<br><br>Deuterium +{Deuterium}<br>Food +{Food}<br>Duranium +{Duranium}<br>Tritanium +{Tritanium}</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Deuterium:4500;Food:4500;Duranium:450;Tritanium:450;Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Workshop</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B95B16584A013592C030A8BF057FA4B6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Workshops are used to craft  items.<br>Crafting an item costs resources and takes time.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Workshop.DreadnoughtWeaponry</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F503A44B4B3D866E92440E855CBBAC79</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces crafting cost for torpedoes by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Workshop.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">00A0583F4296DAEB90E364A9DC6CD4EA</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces crafting times by -25%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Workshop.Efficiency</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">09CAEEA1486E6A047C8912B64EDFAA25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces crafting cost by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Workshop.ViidianWeldingDevice</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1904F8AF460CECED27ACF5BA03C2D2BF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces crafting times by -25%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6609333343C57FF5F722D1B6582DB515</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Sub-light travel inside a solar system.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Warp</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8C7D36C747E0F7833AF7A090B269CE81</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Superluminal travel into the final frontier.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse.EnhancedThrusters</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">689B3D1F4403FA8F14E195AC21B2454B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases energy threshold for the propulsion system in combat by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse.MindPilotingLink</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">009A324C49A313FF6279F19B956B7BE5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases rotation speed in combat by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse.GotanaRetzModulator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3FCFAD6C44F6DC4BCAD30087FA255507</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases energy threshold for the propulsion system in combat by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse.ModifiedTrajectorMatrix</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DC39603F44208B505638C185100B7B00</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases impulse engines flight speed within solar systems by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Warp.OmegaPower</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4A30E2E04968AE31E572C1AA98BD5322</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases warp flight speed between solar systems by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Warp.LimitedTranswarp</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5A408D20452D68AF08900EACBB2755D8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases warp and impulse engine flight speed by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">88F4420F4CA498D10D1212B8366F252F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Construct shuttles that can be used in points of interests and missions.<br>Provides {Slots} shuttle slots.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Slots:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Hyperspanner</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5CC326634E64186A976D7CA95DF9AB1E</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces shuttle construction time by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">47FADCA8432273CAB2FD4CBC6107AA12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Provides +{Slots} additional shuttle slots.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Slots:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.EfficientDesign</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">363570B64B64492352B048B0CB007A69</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces shuttle construction cost by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BC435C6342789D51AE1494A0F76E890D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Provides +{Slots} additional shuttle slots.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Slots:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.DeltaFlyer</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A1D635574C2F192A39C700B26A044448</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">This ultimate shuttle class has a vastly improved chance to succeed in missions.<br>Unlocks the Delta Flyer as a shuttle.<br> <br>The Delta Flyer has the highest base success chance and survivability of all shuttles.<br><br>Limited to one.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F7D89340453FDA6F10297EA8222C3E28</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>You periodically get a trade offer every now and then.<br><br>Trades require you to trade one resource against another. <br><br>Trades need a certain amount of time to complete and only one can be active at a time.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing.ExpandedCargoHolds</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">19</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2FF85BA64CFC9CCB819FFB84EA4CA444</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Increases the time that trade offers stay available by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing.TradeProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">524AD3D94D9E746E5956999C6725CFE4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>The amount of resources gained per trade improves by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing.MicroSlipstreamDrive</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">21</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18DBABEC4D79FBBE9D9C50BA2A03DA87</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces trading time by -{Bonus}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing.TradeNetworkExpansion</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">19</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3C83918345B48936ADC191A14C47F241</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the time it takes to get a new trading offer by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Hull.HullRepairEfficiency2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">36BC2F5F4B152A31BB12598336D367BE</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases hull repair for each work team by +{Bonus} Hull Integrity per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:3</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Main.WarpCoreEfficiency2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9B44F951411CD7FE536170998403F207</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Improved Deuterium to Energy conversion.<br>{Cost} Deuterium now provides {Gain} Energy.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Cost:1;Gain:7</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Shuttlebay.Aerowing.DiplomatsEar</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3FEF48B8410F812700906EB9E6F41DF1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>The amount of resources gained per trade improves by an additional +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Storage.Compartment</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C77CA260416047ED269C85B8BCD4C76F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Basic storage facility that increases the storage capacity for a chosen resource.<br><br>Deuterium +{Deuterium}<br>Food +{Food}<br>Duranium +{Duranium}<br>Tritanium +{Tritanium}</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Deuterium:500;Food:500;Duranium:50;Tritanium:50;Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Engineering.Engines.Impulse.EnhancedThrusters.2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">407AD18B4C7BE036EB7995BC728D5F30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases energy threshold for the propulsion system in combat by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BatteryCompartment.SmallBatteryCompartmentLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7868BA6545947453B5F2DF9CAEDD0417</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Stores surplus energy from the warp core.<br><br>Can temporarily provide up to {Capacity} stored energy before the grey-mode gets activated</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BatteryCompartment.SmallBatteryCompartmentLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">098D252241414B9B385AA6A9ACCB8B44</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases energy storage capacity by +{CapacityBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BatteryCompartment.LargeBatteryCompartmentLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">003F2EDE494FEDFBCB8FD8A037C9720E</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Stores a large amount of surplus energy from the warp core.<br><br>Can temporarily provide up to {Boost} stored energy before the grey-mode gets activated.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Boost:300</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BatteryCompartment.LargeBatteryCompartmentLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6E2DCE684FE8E0866CFABAB86000AF93</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases energy storage capacity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:150</td>
  </tr>
</table>