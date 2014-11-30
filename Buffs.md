# Buffs - the new Xonotic powerups  
  

## Backstory
With the limitations of the current powerup system becoming apparent, we decided to create a new system that balances well and is fun to play.  
This new system, is the buffs mutator. Built into the mutator system that powers Xonotic's gamemodes and gameplay mutators (instagib etc), the buffs are both self contained and flexible, allowing easy modification to the code in a single file.  
  
## Options  
Each and every buff can be customized and disabled with cvars (check mutators_mod.cfg in the autoexec folder to see available options). 
When dropped, by default a buff will randomize its type to another buff type. This behavior can be disabled with the g_buffs_randomize cvar.  
Clients are able to prevent picking up another buff once they are holding the buff they want by setting cl_buffs_autoreplace to 0.  
  
## Map support  
By default, buffs will try to replace powerups on the map.  
An option is available to replace flags with buffs in non-CTF gamemodes, but is disabled by default.  
Quake 3 buff items are fully supported, along with team based buffs, to allow for some fun gameplay on old maps.  
If no powerups or other items to replace are available, 5 buffs will be spawned randomly around the map, and will reset their random location whenever dropped. This behavior can be disabled with the g_buffs_spawn_count cvar.  
  
## Powers  
Each buff is unique and increases the carrier's abilities slightly in 1 way.  
Listed below is each of their abilities;  

**Ammo**  
+ Weapons don't use ammunition  
  
**Resistance**  
+ Acts like a full set of armor; 70% damage reflected  
  
**Medic**  
+ Increased regeneration power, chance to survive a fatal hit  
+ Decreases health rot rate by 80%  
  
**Vengeance**  
- Increases carrier's taken damage by 10%  
- Reduces carrier's dealt damage by 10%  
+ Deals 60% of carrier's taken damage to the attacker (target still takes full damage)  
  
**Bash**
+ Increases knockback/force to enemies by 200%  
+ Increases self knockback/force/laserjumps by 20%  
  
**Disability**  
+ Reduces shot enemy's speed by 30% for 5 seconds  
+ Slows shot enemy's attack rate by 50% for 5 seconds  
  
**Speed**  
- Increases taken damage by 20%  
+ Speeds up attack rate by 20%  
+ Increases movement speed by 70%  
+ Increases regeneration rate by 20%  
  
**Vampire**
+ Heals attacker by 60% of dealt damage  
  
**Jump**  
+ Increases jump height by about 300%  
  
**Flight**  
+ Decreases gravity by 70% to give the illusion of flying (true flight is not antilagged, so it was not used here)  
  
**Invisible**  
+ Carrier becomes almost (40%) invisible  