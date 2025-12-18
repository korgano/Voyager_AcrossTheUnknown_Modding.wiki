`TechTree_Crew` controls the unlock costs(?) and durations for crew related technologies and rooms.

# Sheet: Tiers

| TagName | Tier | TierSlot | Cost_SciencePoints | Cost_Dilithium | Cost_Tritanium | TimeToComplete | bForceHidden | bForceAlreadyUnlocked | bImportant | bUnlocksFeature |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tech.Crew.Tier.0 | 0 | -1 | 0 | 0 | 0 | 0 | False | False | False | False |
| Tech.Crew.Tier.1 | 1 | -1 | 0 | 0 | 0 | 0 | False | True | False | False |
| Tech.Crew.Tier.2 | 2 | -1 | 60 | 6 | 0 | 4 | False | False | False | False |
| Tech.Crew.Tier.3 | 3 | -1 | 90 | 8 | 25 | 6 | False | False | False | False |
| Tech.Crew.Tier.4 | 4 | -1 | 120 | 10 | 50 | 8 | False | False | False | False |
| Tech.Crew.Tier.5 | 5 | -1 | 150 | 15 | 75 | 10 | False | False | False | False |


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
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.CrewQuartersLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FC1E464E4A2B5BB1F5C498BEFFC9B378</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Accomodates {Capacity} Crew Members in standard starfleet quarters.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:8;MoraleBonus:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.OfficersQuartersLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B554C7074B3A4BA4C646EB829688345C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Accomodates {Capacity} Crew Members in large, luxurious quarters. <br>Raises morale by +{MoraleBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:4;MoraleBonus:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.EnlistedQuartersLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4A5C03434D5D6181DC6322B597E3795D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Accomodates {Capacity} Crew Members in high-density, limited-quality quarters.<br><br>Lowers Morale by {MoraleReduction} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:10;MoraleReduction:-1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.CrewQuartersLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2C329EB44D80BCE73608FD83BAE6B871</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases crew capacity by +{CapacityBonus}.<br>Increases morale by +{MoraleBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:4;MoraleBonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.OptimizedEnergyConsumption</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">,</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0CB876ED49AAA2448204ED9D14DBFF37</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces energy cost for Crew Quarters and Officers' Quarters by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.EnlistedQuartersLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A735236442E7A993C5D964B73536A2AB</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases crew capacity by +{Bonus}.<br>Deteriorates Morale per cycle from {CurrentMoraleReduction} to {NewMoraleReduction}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:6;CurrentMoraleReduction:-1;NewMoraleReduction:-2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.AdvancedLivingStandards</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">94FFEB3D4E35BE67486DDBA308F069A5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale bonus for all Officers Quarters by +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Quarters.OfficersQuartersLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">051572C14B72ECAC29B51798852DC69D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases quarter capacity by +{CapacityBonus}.<br>Increases morale gained by +{MoraleBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:2;MoraleBonus:1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.VidiianSurgicalDevice</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F5F0617A4394F06B6CF769B12AE18B83</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Patients in sick bay have a small chance of {Chance}% to instantly recover each cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Chance:4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.SickBayLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5163225745A93DE6CCD448850D705B60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Heals injured or sick crew members and heroes over time. Has a patient capacity of {Capacity}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.SickBayLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13F2FD86467A3FE65FB78CBFC0B35516</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases patient capacity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.SickBayLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">44EA1EBE4F986E0F3AE5A7ADC15F0772</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases patient capacity by {Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.NucleogenicBiobed</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3E61EE554C38B4E1BB6084B26108D7CC</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces base treatment time by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.ExobiologyMedicine</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E6641DBC4B3E32656C3CB482EA8B00DA</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces base treatment time by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.BorgLaserScalpels</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3C4370324CFC57A026ADBDA380DCF05B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces the amount of crew needed to keep a sickbay running by -{CrewNeeded}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CrewNeeded:2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.EnhancedImmuneResponse</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">745188AF4FB10167C7D2C68A1DB3D6DB</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases the time by +{Bonus}% that the conditions sick, gravely sick or severely injured take to get worse.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.AllocatorEfficiencyModule</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B14A60A341ABADDE1482028468F86DC1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces energy cost for sick bays by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.SickBay.AntiRadiationVaccine</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">35FFFDBA4051C74F1D9232B0B10FAC3F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the chance of crew getting a radiation sickness while flying through a Neutronic Storm by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.MessHallLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">53AAB5FD4B3A9C20A9A5B6A74B6A6CF5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Provides the crew with food.<br>Replicator Rations cost {DeuteriumCost} Deuterium per {CrewFed} crew members fed and increase morale by +{MoraleBonus} per cycle.<br>Emergency Rations have no cost but reduce morale greatly by -{EmergencyPenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DeuteriumCost:1;CrewFed:5;MoraleBonus:10;EmergencyPenalty:50</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.MessHallLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D6FB79EF43492F898CA44AB7ACA10A03</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks the Food Rations option.<br>Food Rations cost {FoodCost} Food per {CrewFed} crew member fed.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FoodCost:1;CrewFed:3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.EnhancedQualityReplicators</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0A3428A94488C485E43254A0D064FF71</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale bonus for Replicator Rations by +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.TrabeNutriplexer</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B44DD08D4988363A8E205BA5E81F0031</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Decreases the morale penalty for Emergency Rations by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.DoubleFoodRations</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B70AD66A463095FB04CEC79F5235834C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks the Double Food Rations option.<br><br>Double Food Rations cost {FoodCost} Food per {CrewFed} crew members fed. But increase morale by +{MoraleBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FoodCost:2;CrewFed:3;MoraleBonus:8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.DeuteriumWasteReduction</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10E7852F4CF083B6CC60029A885AE468</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases the number of Crew Members fed per 1 Deuterium by +1.<br>1 Deuterium now feeds 6 Crew Members.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.GeneticResequencer</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">74F318A94F2614EDD2AE2CA93AA9F9CB</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">All Food Rations additionally increase morale by +{MoraleBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.MessHall.NeelixDelight</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">140</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1D8F23AD48D43A2B78889BA4E1FFCA25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases the number of Crew Members fed per {FoodCost} Food by +{CrewFedBonus}.<br>{FoodCost} Food now feeds {CrewFedTotal} Crew Members.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FoodCost:1;CrewFedBonus:1;CrewFedTotal:6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.HolodeckLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6A051A0D457CFD34BF44BA8033470195</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Morale simulation: Raises morale by +{MoraleBonus} each cycle by providing entertainment to the crew.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.HolodeckLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">081BB41143CD38308F80AFB7D345132C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale bonus by +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">XPGain:5;MoraleBonus:8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.DisableSafetyProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">63FE27884C93109201AC06BCC912167B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Heroes have a chance of {Risk}% per cycle of getting injured while training in the Holodeck but the XP is increased by +{XPBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Risk:5;XPBonus:3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.HolodeckEnergyEfficiency</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D9D82FCD46CDE98C9DAA208E5C525B0C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces holodeck energy cost by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.AdvancedHolodeckSimulationTechnology</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">140</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B26F5E714B0625318A3061822DDC7B93</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Training Simulation: Increases XP by +{XPBonus} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">XPBonus:2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.CognitiveStimulationProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0ADD1D7A43396F04C86767810BFDFE09</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Morale Simulation: Increases morale bonus by an additional +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.ExpandedHolodeckProgramLibrary</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D6BD343D4D079514D0D0EF972882B118</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Morale Simulation: Increases morale bonus by +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Holodeck.HolodeckLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C4D4F5B7440F4A807702C680C66A923F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale bonus by +{MoraleBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:2;MoraleBonus:8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.ObservatoryLounge.ObservatoryLoungeLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3BDBC3CB43E42AFDD5CA66A0B5DFBF24</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale by +{MoraleBonus} per cycle but reduces hull integrity by -{HullPenalty}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:6;HullPenalty:40</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.ObservatoryLounge.ObservatoryLoungeLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">96F12E694E1F677AAAFF119D19415182</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale by +{MoraleBonus} per cycle but reduces hull integrity by -{HullPenalty}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:9;HullPenalty:50</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.ObservatoryLounge.BlastShutters</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">138A43C84122B83DE94AC69F06EE5653</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the Hull integrity penalty of Observatory Lounges by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Morale.InspiredWorkforce</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">43D2B31F451E2353264E619B777D514C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">High Morale threshold: Bonuses are increased by +{Bonus}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Morale.MoraleStabilityProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3673CE314FE3464777CF06A8AF6AE9D7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Low Morale threshold: Penalties are decreased by -{Bonus}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Morale.SynapticStimulator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D39A896D4ECF49482B151FA410A913FE</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Permanent morale bonus of +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Morale.SynergisticPerformanceBoost</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FD066E9248885C20ECB31CB29FC5F105</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">High Morale threshold: Bonuses are increased by an additional +{Bonus}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Crew.Embassy.DefensePact</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">209E5CCB4AD91785BB0013B89E77061F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Pay less for allied ships.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
</table>