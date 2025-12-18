`TechTree_Science` controls the unlock costs(?) and durations for science related technologies and rooms.

# Sheet: Tiers

| TagName | Tier | TierSlot | Cost_SciencePoints | Cost_Dilithium | Cost_Tritanium | TimeToComplete | bForceHidden | bForceAlreadyUnlocked | bImportant | bUnlocksFeature |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tech.Science.Tier.0 | 0 | -1 | 0 | 0 | 0 | 0 | False | False | False | False |
| Tech.Science.Tier.1 | 1 | -1 | 0 | 0 | 0 | 0 | False | True | False | False |
| Tech.Science.Tier.2 | 2 | -1 | 60 | 6 | 0 | 4 | False | False | False | False |
| Tech.Science.Tier.3 | 3 | -1 | 90 | 8 | 25 | 6 | False | False | False | False |
| Tech.Science.Tier.4 | 4 | -1 | 120 | 10 | 50 | 8 | False | False | False | False |
| Tech.Science.Tier.5 | 5 | -1 | 150 | 15 | 75 | 10 | False | False | False | False |


# Sheet: Techs

<!-- Complex table converted to HTML for better structure preservation -->
<table border="1" style="border-collapse: collapse; width: 100%;">
  <tr>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TagName</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tier</th>
    <th style="font-weight: bold; padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TierSlot</th>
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
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.ScienceLabLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C2CEBB914F1F0E1C84DD65950184FCA5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Allows to analyze found objects.<br>Unlocks the tech tree and enables research of technologies.<br>Base Research Speed is {BaseRate}%.<br><br>Generates +{Gain} Science Points each cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BaseRate:100;Gain:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.ScienceLabLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">49849E154D6D934FE31CAAA75CFBC4B2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Science Points per cycle by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.Eureka</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F53B33C342594A0063C8D4A7852A90DF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Researching a technology instantly gives +{MoraleBonus} morale.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.AdvancedNeutronMicroscope</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">AD05F5634FCF1AE89310AA87F15457FB</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases research speed by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.ScientificMilestone</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">048F131748D07D829A8CC8B2C91987E4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases research speed by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.HistoryofHumankind</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">317620A8422E0F2F077DA4A86CB17328</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Each Sciences lab raises morale by +{MoraleBonus} each cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.ScienceLab.ScienceLabLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">75EE22934A1595B26E58DEA6BC080524</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Science Points per cycle by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.HydroponicsGardenLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">860F4C5D4844F62FAFAAF580EB43FC47</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Produces {Gain} Food every {Cycles} cycle by growing plants in a non-soil medium.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Gain:50;Cycles:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.HydroponicsGardenLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">ED01B53F457D045CE5C3DAAEEBB577F5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Food produced by an additional +{Bonus}.<br>+{Output} Food every {Cycles} Cycles.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20;Cycles:10;Output:70</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.HydroponicsGardenLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">333B1DF94DAF64E49EDBFA8A942D819D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Food produced by an additional +{Bonus}.<br>+{Output} Food every {Cycles} Cycles.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20;Cycles:10;Output:90</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.AdvancedLightingModule</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FF4CF47C45B0F87E70B94A95A6699511</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Lowers energy upkeep of Hydroponics Garden and Hydroponics Bay by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.HydroponicsBayLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">002E086346ADCC6C8E8766ABE5885470</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Produces a large amount of {Gain} Food every {Cycles} Cycles by growing plants in a non-soil medium.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Gain:250;Cycles:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Hydroponics.HydroponicsBayLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">710EF7AE4A2FFD8939F78BA972D4001B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Food produced by an additional +{Bonus}.<br>+{Output} Food every {Cycles} Cycles.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:200;Cycles:10;Output:450</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.WasteDeAssembler.WasteDeAssemblerLevel1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9A1F97CB40692EB5C28EB69D3320A6F1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Produces Deuterium or Duranium from organic or inorganic waste.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.WasteDeAssembler.RadiationRecycling</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A04229874B5E2BCCD6A435A817ADC96C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces Waste De-assembler production time by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.WasteDeAssembler.WasteDeAssemblerLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4DA08BA14C563183E6B48397406270B6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases resource production by +{Bonus}%.<br><br>Unlocks the option to produce Tritanium.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.StellarCartography</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3B3756D4400A2D292AD10589454BD27B</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Allows to scan Points of Interests in systems.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.ActiveScanNavigation</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">931A324F4F91B0AC36B6D9873DEDF3D8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">See the resource type of a Point of Interest while scanning.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.ResourceAnalysisSensors</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">245F92CB49FCC926436B808A648083C2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">See the amount of resources at a Point of Interest while scanning.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.AstrometricsLab</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">72F721C449FA2E6387A66E81734624CF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Allows to scan Points of Interests in nearby systems.<br>See the resource types and amount of a Point of Interest in another system while scanning.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.ThreatAssessmentSensors</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">38C5DE094F7A4901650EA4A93DFBE957</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">See ambush chances of Points of Interests while scanning, both inside the system and in other systems.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.StellarCartography.NebulaScanning</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3D79DFCC409ECAE1E8359A93BEE87395</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Allows to scan in and out of Nebulas</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.TransporterRoom</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B0CDE84548454A13C65054A8EFD07560</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Can transport lifeforms and small, inanimate objects.<br><br>Makes away missions possible.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.FieldTraining</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8B59A2F841EBA5D3F2B5E9BE23932CFF</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases XP gain for Heroes in Away Missions by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.TransporterRoomLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DFD1BE364B106F0EB23E02985D283170</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Increases rewards in Away Missions by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.RegenerativeFusion</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E794CD254F7FF73D807084B02B0B375F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces Fatigue impact in Away Missions by {Impact}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Impact:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.FieldStudies</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">13</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">998288694D0C4E050C2A68B8FB221A46</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases XP gain for Heroes in Away Missions by an additional +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.TransporterRoomLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B2A917FA46AA4815032D7BA5889BE3FC</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Increases rewards in Away Missions by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.CorticalStimulator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D56ED5B7453CDD2B0E1F95A8BE5D28A1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases all attributes for heroes in away missions by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.NavigationalDeflector.Level1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9B02D5DE466AF25AC5F7E4AC039FCE67</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Shields the ship from incoming damage during travel.<br><br>-{Reduction} damage reduction.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduction:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.EnergyDissipater.EnergyDissipater</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B0F147C24920D2CE208C64B1DE8A0D08</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Disables all enemy systems for {Duration} seconds.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Duration:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.EnergyDissipater.EnergyDissipaterLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">34818AA64FCFDA697660C5BB7B2A149D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Significantly increases disable time.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Other.HolographicShipProjector</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A83DB4794F546C159AE7FF8DED33131C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Projects a false image of Voyager.<br>Enemies can attack the hologram which saves Voyager from getting hit.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Other.TelsianMiningLaser</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1187A98D48FFEA2E030A869198F49FB9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases gathered resources from Points of Interests by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TransporterRoom.LinkedBeaming</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">06BDBF6A42AE3F2441628AB277AB621F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases gathered resources from Points of Interests by {Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Other.CommunicationJammer</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2386D3D8499653F272EAFFBB944E2477</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Lowers enemy fire rate by -{Debuff}%</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Debuff:20</td>
    
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.CloakingDevice.CloakingDevice</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9571755C4848A23EF53B0598F4AC2510</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks a new combat ability:<br>Voyager cloaks and can easily flee combat.<br><br>The cloaking device takes time to charge.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.CloakingDevice.OptimizedCloakingMatrix</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">17</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">200D5E904C3A619767B30CB6EF51DE52</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces energy cost of cloaking device by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.SensorArray.Level1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">19</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2EBBC50B438BC258DE5E31928D4A29D4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables use of Sensor Array in dialogues and Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.SensorArray.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">19</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">09462EFD4A390731137D66B7F4D3E709</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options.<br><br>Increases chances of Sensor Array options in Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.SensorArray.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">19</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">01FD6AB741D1978CF1CE3E80F6B72059</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options.<br><br>Increases chances of Sensor Array options in Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TractorBeam.Level1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">57E568B4418464A841C9DF8B5B04F198</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables use of Tractor Beam in dialogues and Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TractorBeam.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">76175277462913D67113739DBE0B3B8F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options.<br><br>Increases chances of Tractor Beam options in Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.TractorBeam.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8EF9CB6946048249CCF39991ABBC90C9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options.<br><br>Increases chances of Tractor Beam options in Points of Interests.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.Other.MobileEmitter</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D63F902543819CD8165322A6447EC4A3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">The Doctor can now participate in away missions.</td>
  <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BioLaboratory.Level1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BB05C2064BA2564766D60FA11F9E519A</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Produces Gel Packs from Food &amp; Tritanium.<br>Increases storage capacity of Gel Packs and Borg Nanites by +{BioLabStorage}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BioLabStorage:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BioLaboratory.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1DE0D31246834E57FC2F9C9DEF563EA5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases the amount of resources produced per production from {OldYield} to {NewYield}, but increases cost per cycle.<br>Increases storage capacity of Gel Packs and Borg Nanites by an additional +{BioLabStorage}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">OldYield:1;NewYield:2;BioLabStorage:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BioLaboratory.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5FFC7D0E48EE31C31F8C8F8EAD14090C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases the amount of resources produced per production from {OldYield} to {NewYield}, but increases cost per cycle.<br>Increases storage capacity of Gel Packs and Borg Nanites by an additional +{BioLabStorage}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">OldYield:2;NewYield:3;BioLabStorage:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BioLaboratory.OptimizedSynthesis</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">94E712454332AA92E35CE080B7CAFE4A</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces Food/Deuterium cost per cycle by -{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.NavigationalDeflector.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DB669D51448B0C478506BBAFFA4CD6E6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces Hull damage taken while flying and in spatial phenomena by an addtional -{ReductionBonus} per cycle.<br><br>-{ReductionTotal} damage reduction.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">ReductionBonus:5;ReductionTotal:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.NavigationalDeflector.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1781D91A4D79B8AC5C4ED5A6497E04F4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces Hull damage taken while flying and in spatial phenomena by an addtional -{ReductionBonus} per cycle.<br><br>-{ReductionTotal} damage reduction.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">ReductionBonus:10;ReductionTotal:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BussardCollectors.BussardCollectors</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">21</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5AF5D4A44EDB3108B5C4AC92E6CCB271</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables use of Bussard Collectors in dialogues and Points of Interests.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BussardCollectors.Level2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">21</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">07635AF347574BF92BF9DFA48A7508FC</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options. <br><br>Increases chances of Bussard Collectors options in Points of Interests.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BussardCollectors.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">21</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11DFC3CB405D2ACD1CB97CA38BB7ED56</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks new dialogue options. <br><br>Increases chances of Bussard Collectors options in Points of Interests.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.EnergyDissipater.Level3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">05E3C231492B8F17893A65927BF722E0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Significantly increases disable time.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
</table>