`TechTree_Borg` controls the unlock costs(?) and durations for Borg technologies and rooms.

# Sheet: Tiers

| TagName | Tier | TierSlot | Cost_SciencePoints | Cost_Dilithium | Cost_Tritanium | TimeToComplete | bForceHidden | bForceAlreadyUnlocked | bImportant | bUnlocksFeature |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tech.Borg.Tier.0 | 0 | -1 | 0 | 0 | 0 | 0 | False | False | False | False |
| Tech.Borg.Tier.1 | 1 | -1 | 0 | 0 | 0 | 0 | False | True | False | False |
| Tech.Borg.Tier.2 | 2 | -1 | 60 | 6 | 0 | 4 | False | False | False | False |
| Tech.Borg.Tier.3 | 3 | -1 | 90 | 8 | 25 | 6 | False | False | False | False |
| Tech.Borg.Tier.4 | 4 | -1 | 120 | 10 | 50 | 8 | False | False | False | False |
| Tech.Borg.Tier.5 | 5 | -1 | 150 | 15 | 75 | 10 | False | False | False | False |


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
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgRegenerationAlcove.BorgRegenerationAlcove</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">980D36B049F63EE0B9EFFA8E3F988C92</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Essential for Borg crew, instead of needing accomodation in quarters they regenerate here. <br>Accomodates 10 Ex Borg.<br><br>Lowers Morale by -{Penalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Penalty:1</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgRegenerationAlcove.BorgRegenerationAlcoveLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2CA0605E4F42DF6D5FAADD9F92E50BE0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Ex Borg capacity by +{CapacityBoost}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBoost:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgMaturationChamber.BorgMaturationChamber</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F09BCC764FAE15D60E70E39BAEC38F51</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Produces +{ProductionAmount} Ex Borg every {ProductionTime} cycles.<br><br>Lowers Morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">ProductionAmount:1;MoralePenalty:3;ProductionTime:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgMaturationChamber.BorgMaturationChamberLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C8F55E9B47CD86093923BBB8A6D6830F</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the time needed to produce Ex Borg by -{TimeReduction}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">TimeReduction:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgNeuroElectricFieldGenerator.BorgNeuroElectricFieldGenerator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C9CE017E489B1D69CB8D7CBF13AD3978</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Treats and heals all sick and injured Crew &amp; Ex Borg slowly over time. (Half as fast as a sick bay.) <br>But has a high patient capacity of {Capacity}.<br><br>Lowers Morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Capacity:15;MoralePenalty:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgNeuroElectricFieldGenerator.BorgNeuroElectricFieldGeneratorLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5280728E446CDFFC1A1D6784DEBFBF04</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases patient capacity by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgNeuroElectricFieldGenerator.Vinculum-Anti-ViralAgent</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C3E5AE4643C2A0F8E59D5A829E3AE8D6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the treatment time of patients by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgEnergyBeamWeaponry.BorgEnergyBeamWeaponry</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FC8F5A7248FFED924FF74E835C066163</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables the use of Borg Cutting Beam in combat. <br><br>Fires a powerful beam that deals very high damage to hull but deals low damage against shields.<br><br>Each additional Borg Cutting Beam Control Room provides the following benefits: <br>Increases Borg Cutting Beam energy threshold by +{BeamBonus}.<br>Increases weapon subsystem health in combat by +{WeaponHealth}.<br><br>Lowers Morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BeamBonus:2;WeaponHealth:40;MoralePenalty:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgEnergyBeamWeaponry.BorgEnergyBeamWeaponryLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4DA6185F4FCB88094579A7BBD0E7580A</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Borg Cutting Beam damage by +{BeamBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BeamBonus:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgEnergyBeamWeaponry.BorgEnergyBeamWeaponryLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0FAD7283450F6DEE7F9267B150D2F9EA</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Borg Cutting Beam damage by an additional +{BeamBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BeamBonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgEnergyBeamWeaponry.TetreonParticleMatrix</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6D31EEB3416CCB12B12203B0785E1F4C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Fire Rate of Borg Cutting Beam by +{BeamBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">BeamBonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgShieldMatrix.BorgShieldMatrix</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">42DC827D4459C4A7C4349EA0F5B0D551</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces all damage taken by +{DmgReduction}%. <br><br>Each additional Borg Shield Matrix increases damage reduction by +{ShieldFactor}%<br><br>Lowers Morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DmgReduction:10;ShieldFactor:4;MoralePenalty:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgShieldMatrix.BorgShieldMatrixLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FD459DCE43E933356BB5AC9AD0DE04A0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases damage reduction by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgARU.BorgARUFacility</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5CBBDF58426F0C5565D8B2BF14C77B37</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Passively repairs the Hull Integrity by +{RepairAmount} hull each cycle.<br><br>Passively repairs systems during combat.<br><br>Lowers Morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">RepairAmount:5;MoralePenalty:2</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgARU.BorgARUFacilityLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">849AF7404832C6377377079B80FAEC68</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Increases Hull Integrity repair per cycle by +{Bonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:5</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgTactics.Resistanceisfutile</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E6E473EE4C4292F2BDA8EE95FEDC9DE1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Lowers enemy surrender threshold by {Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgTactics.NeuralNetworkInterrogation</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7395CF914BE11D074F32C99B287CFD89</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Enemies surrender a lot more resources when they surrender in combat.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgTactics.DataMiningProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FC7A994F451E78109D3D1FABE6EF6854</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Enemies surrender a lot more resources when they surrender in combat.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.MessHall.BorgFoodRations</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4179B9F34C3D1A296F37AE8C0DEC5A4D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Unlocks Borg Food Rations in the Mess Hall.<br><br>Doesnt taste good but is super cheap.<br>Borg Food Rations cost {FoodCost} Food per {CrewFed} crew member fed. But lower morale by -{MoralePenalty} per cycle.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FoodCost:1;CrewFed:10;MoralePenalty:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Science.BioLaboratory.BorgNanites</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10BAB46D4447D447367BF8A57E94B3D1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks the ability to produce Borg Nanites from Deuterium &amp; Tritanium in the Bio Laboratory.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BorgArmorModule</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DFB88EA6480AEE0979746D867CD3ECFE</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Hull Integrity by +50</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Borg.BioDampener</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9AA66F6F4346A429F5E3EA8853EBDB8C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Unlocks the ability to produce Borg Nanites from Deuterium &amp; Tritanium in the Bio Laboratory.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
</table>

