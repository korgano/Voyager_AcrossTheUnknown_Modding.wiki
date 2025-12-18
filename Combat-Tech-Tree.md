`TechTree_Combat` controls the unlock costs(?) and durations for combat related technologies and rooms.

# Sheet: Tiers

| TagName | Tier | TierSlot | Cost_SciencePoints | Cost_Dilithium | Cost_Tritanium | TimeToComplete | bForceHidden | bForceAlreadyUnlocked | bImportant | bUnlocksFeature |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Tech.Combat.Tier.0 | 0 | -1 | 0 | 0 | 0 | 0 | False | False | False | False |
| Tech.Combat.Tier.1 | 1 | -1 | 0 | 0 | 0 | 0 | False | True | False | False |
| Tech.Combat.Tier.2 | 2 | -1 | 60 | 6 | 0 | 4 | False | False | False | False |
| Tech.Combat.Tier.3 | 3 | -1 | 90 | 8 | 25 | 6 | False | False | False | False |
| Tech.Combat.Tier.4 | 4 | -1 | 120 | 10 | 50 | 8 | False | False | False | False |
| Tech.Combat.Tier.5 | 5 | -1 | 150 | 15 | 75 | 10 | False | False | False | False |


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
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.PhaserArray.PhaserControlRoom</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6BF997A1422AAAAFACE38A85516B6EC5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables the use of phaser array in combat. <br><br>Fires a powerful beam that deals moderate damage to shields and moderate damage to hull. <br>Providing more energy to Phasers increases the fire rate.<br><br>Each additional Phaser Control Room provides the following benefits: <br>Increases Phaser energy threshold in combat by +{PhaserThreshold}. <br>Increases weapon subsystem health in combat by +{WeaponHealth}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">PhaserThreshold:2;WeaponHealth:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.PhaserArray.PhaserControlRoomLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2E933E7648B9C8A07FCABD94A01F4B90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Phaser damage by +{DamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:10</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.PhaserArray.PhaserControlRoomLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8B57CCE94C9BB671713BCD9ADD5608D2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Phaser Damage by an additional +{DamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.PhaserArray.VaadwaurTargetingTechnology</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">A391DEF04E335A1C1748F68C1FC655D4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Fire Rate of Phasers by +25%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.PhaserArray.HirogenHuntingLaser</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">571416E74621F44B81D974AEE6CAAAD0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases shield penetration of phasers by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbay</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7C73EDD6420246831C222E9140435881</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Fires torpedoes that deal massive damage to the Hull but are almost useless against shields.<br><br>Enables the production of torpedos in the workshop.<br><br>Each additional Torpedo Launch Bay increases the fire rate of Torpedoes.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.QuantumTorpedoes</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B5250B14437BA9A82F87FEB627843539</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Torpedo Damage by +{DamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:15</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.EMPTorpedo</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F41F09A64BE9566BE37469B536C1D858</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases torpedo damage to shields by +{ShieldDamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">ShieldDamageBonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbayLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">15B817584EB0CF932CBC70B1DE13C341</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Torpedo Damage by +10%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.TorpedoLaunchbayLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">91C149B4417F09780E84ABAE393F696C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Torpedo Damage by an additional +{DamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.DreadnoughtAI</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">780EBFDD4CFEC4778359D1921726CD59</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases speed of torpedoes by +{SpeedBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">SpeedBonus:50</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.TorpedoLaunchBay.PralorWeaponTechnology</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E16B5D424C4B5E89B837EBB065A00253</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Torpedoes gain a small shield penetration.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.DisruptorArray.DisruptorArrayControlRoom</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">B9E3A47E422564E29D6C769C67C18AF9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Enables the use of Disruptor Array in combat. <br><br>Fires a pulse that deals high damage to shields but deals low damage against hull.<br><br>Each additional Disruptor Control Room provides the following benefits: <br>Increases Disruptor Energy threshold by +{EnergyThreshold}.<br>Increases weapon subsystem health in combat by +{WeaponHealth}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">EnergyThreshold:2;WeaponHealth:40</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.DisruptorArray.VidiianHyperthermicchargedDisruptorTechnology</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">924C83A147BED68EA583D4A9145318A8</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Fire Rate of Disruptors by +25%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.DisruptorArray.DisruptorArrayControlRoomLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3ED1C4AA433553BCDDD9DA919075942E</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Disruptor Array Damage by +10%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.DisruptorArray.DisruptorArrayControlRoomLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">EFFCC7844DBD389CA94764A678805C7E</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Disruptor Array Damage by an additional +15%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd"></td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.ShieldGenerator</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">0</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3AA823C84B29367356EFDEA0EAE366F5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Provides Voyager with shields during combat.<br>Raises shield capacity by +{CapacityBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:75</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.ShieldGeneratorLevel2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">D6C210FB4355D6EECAE42FA59F576E41</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Shield Capacity by +{CapacityBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.ShieldGeneratorLevel3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">6B2DABF844719583856FBEB2697DF2E3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases Shield Capacity by an additional +{CapacityBonus}.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">CapacityBonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.RotateShieldFrequency</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2A2DA908459BA422304B8FBFD6D0629C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces enemy shield penetration by -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.RegenerativeShielding</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">C592640E4DC739D80E125F8F4026AAE2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases shield recharge rate by +{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.ShieldGenerator.PralorShieldTechnology</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">7</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">FDE6A6E84E08C5BA4C5B42A656C8A58C</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Reduces enemy shield penetration by an additional -{Bonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Bonus:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.VictoryCelebrations</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">23775AB84BA7EE59360D0CB9DCDE2A29</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale gain after a won combat by +{MoraleBonus} Morale.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:75</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.SalvageProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">2</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">60</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">14</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">E2B50C1849FD21ACCD8FE4A1544E6225</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases rewards after a won combat by +{RewardBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">RewardBonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.EmergencyForceFields</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">3</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">90</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">16</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">9350AA4F4EE4417168AED0A701757C91</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the chance of crew getting injured in combat by -{InjuryRisk}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">InjuryRisk:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.AdvancedSalvageProtocols</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">11</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">398487574632CC4DC519F08F00907A5A</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases rewards after a won combat by an additional +{RewardBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">RewardBonus:30</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.EnhancedStructuralIntegrityField</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">4</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">120</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">18</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5BE0593444F36C44C99797B28F1FC670</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Reduces the chance of rooms getting damaged in combat by -{InjuryRisk}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">InjuryRisk:25</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.CommendationCeremony</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">70F5A9A842D49D6435C0C9A083C2661D</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale gain after a won combat by an additional +{MoraleBonus} Morale.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:100</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatModifiers.TalaxianDynamite</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">5</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">150</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">20</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">True</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">22A8093A4A2F4E0C78368B9A9B2FC224</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">[NOT WORKING YET]<br>Increases damage of Torpedoes by +{DamageBonus}%.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">DamageBonus:20</td>
  </tr>
  <tr>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Tech.Combat.CombatRewards.CaptainsAcknowledgment</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">1</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">10</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">30</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">12</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">False</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">F5897B8D485190029FBB37AF5731EA70</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">Increases morale gain after a won combat by +{MoraleBonus} Morale.</td>
    <td style="padding: 8px; text-align: left; vertical-align: top; border: 1px solid #ddd">MoraleBonus:50</td>
  </tr>
</table>