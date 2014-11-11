Some have requested it, so here it is; a list of the main changes of the new weapon system updates:  

Major changes (changes noticeable in-game and in config):  
- Some core weapons have been renamed, the new names can be seen here: [http://dl.smbclan.net/docs/wname_changes.txt](http://dl.smbclan.net/docs/wname_changes.txt)  
- Laser gauntlet and electro lightning gun hidden features removed  
- New system for handling weapon cvars has been added, which makes generating custom weapon configs possible from within the game  
- New weapon Arc (lightning gun) has been added. Primary attack shoots a beam of electricity for a medium distance, heals teammates. Secondary burst is planned, not currently implemented. While Arc is not disabled, it does not appear on any maps currently  
- New weapon Shockwave has been added. This weapon is experimental and based on Samual's old blaster concept. It is disabled by default  
- Partially fixed thrown weapons glitching around  
- Electro secondary balls can now be triggered midair (midair combos)  


Some minor (developer) changes:  
- Cleaned up and organised weapon code, weapon specific stuff is now in weapons folder in each VM  
- New ammo type added (plasma), this will replace cells for some weapons  
- Proper handling of Vaporizer (MinstaNex) secondary, uses its own force cvar  


Known issues:  
- Tuba makes no sound  
- Arc healing is overpowered  
- Arc secondary does nothing (suggestion by Mirio: temporarily use zoom)  
- Unknown spectator and weaponreplace bugs (further information will be available later)  

If you're a server owner looking to update your server to the latest and greatest weapon updates, please read this guide on updating:  
https://github.com/MarioSMB/esk-modpack/wiki/(GUIDE)-Important-note-about-recent-updates