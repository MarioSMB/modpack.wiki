Recently, some major changes to the weapons system were added, replacing a lot of cvars and stuff.
This will break your current server config and custom balances, but fear not!
Here is a guide to update your server to the latest mod (and soon 0.8):

1.) Run the regular update steps to bring your mod up to the latest game-breaking features

2.) If you're running custom weapon balance configs, you will need to do a lot of manual labour to get them up to standards.
    Here is a copy of the new Xonotic balance files, apply your cvar changes to these: [http://dl.smbclan.net/docs/balance-xonotic.zip](http://dl.smbclan.net/docs/balance-xonotic.zip)

3.) Some weapon cvars in your server config are no longer valid.  
MinstaNex (now known as Vaporizer) laser modification cvars (g_balance_laser_primary_force_zscale) are no longer required, and if you wish to increase the vaporizer's laser force more than default, use g_balance_vaporizer_secondary_force  
    Vaporizer's main attack now uses cvars g_balance_vaporizer_primary_* instead of g_balance_vaporizer_*  
    The cvars for a few weapons will need renaming, too. Here is a list of the weapon names you will need to update in your server config: [http://dl.smbclan.net/docs/wname_changes.txt](http://dl.smbclan.net/docs/wname_changes.txt)

4.) Do a full restart of your server (quit the game server then reopen it)

5.) Ensure your changes worked (if some things are still broken, make sure you have the latest zzz-misc package, and that you didn't miss any old cvars. You can open bal-wep-xonotic.cfg to find cvars that may have changed

6.) Done! Congratulations, you are now running the latest and greatest Xonotic mod!


If you have any questions or problems, don't be afraid to ask us on IRC at [http://webchat.quakenet.org/?channels=smb](http://webchat.quakenet.org/?channels=smb)