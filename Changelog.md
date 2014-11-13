Changelog for the SMB mod pack
==============================

Finally, here it is; a full change log of the mod pack!  
  
Does not list changes by weapons update, see the dedicated changelog for that in the sidebar  
A few of the notable features in this mod were rejected from the main Xonotic repos, and so we offer them here in a single source as a "mod" pack


Notable changes
---------------

- Buffs mutator (g_buffs), replaces powerups, spawns random buffs around the map or replaces existing powerup spawns, buffs have infinite time but are balanced for this
- Quick menu, accessible with quickmenu command, a mini ingame menu for accessing quick options and mod settings
- Minigames mod (currently in development), allows playing board games and small 2D games ingame using a special GUI, with matchmaking and all the fun stuff
- Gametype vote screen, which appears before the map vote screen at the end of a match, allowing players to vote for the gamemode, sv_vote_gametype
- Scoreboard shows only weapons available
- 4 team CTF; yellow and pink maps can be added to maps, players can bring any flag to their base (this becomes inverted in reverse mode, they must take theirs to any base)
- Support for oneflag CTF variation (players must take the white/neutral flag to the enemy base to score)
- Hats! (g_hats), client can change hate with cl_magical_hax cvar, and hide all hats with cl_nohats
- New gamemode: Jailbreak; kill enemies to send them to jail, capture control points to free teammates from jail ("jailbreak" them), CTF maps work well but need edits
- New gamemode: Conquest; teams must capture the enemy control points to limit their spawnpoints available until they have none left, works on Domination and Onslaught maps
- Manual CTF flag returning, players must carry their flag back to base (in reverse mode, they must take enemy flag back to its base) (g_ctf_flag_return)
- Player's FPS shown in scoreboard (scoreboard_extras)
- Client selectable physics sets (requires server to have physics set defined and enabled), uses server cvars and is predicted (no lag!) (physics command)
- Freeze mutator; (g_freeze) killed players become frozen as in freezetag, auto revive after some time or are revived by teammates, can be disabled per client with cl_freeze
- Zombie Apocalypse mutator; spawns monsters randomly around the map (g_za), monster types can be changed (zombie only by default, g_za_spawnmonster)


Less important changes
----------------------

- Server side option to change the default client announcer (can be overriden from client with cl_announcer_force, doesn't save across servers) (sv_announcer)
- Interchangeable Nexuiz grappling hook texture (cl_nexuiz_hook)
- New nex beam, selectable with cl_particles_newnexbeam (requires g_allow_oldnexbeam)
- Client side minstanex/vaporizer beam, automatically enables on players with ping 200 and over, can be forced off/on with cl_minstabeam
- Variable hit sound pitch depending on damage dealt
- Automatic switching to 3rd person when entering a vehicle (cl_eventchase_vehicle)
- Clickable radar on death/use in some gamemodes (onslaught, conquest), for spawning/teleporting near control points
- Option to force playermodel regardless of team (cl_forcemyplayermodel_always)
- Fixed spiderbot minigun shots not making ricochet sounds
- New vehicle added: Tank LL48; slow driving, shoots an extremely powerful cannonball, requires g_vehicles_extra
- New vehicle added: Yugo; medium speed car designed for stealth, primary and secondary control car visibility, has no attacks yet, requires g_vehicles_extra
- Bonus nades (special powerful nades that are awarded to the player over time), comes in many varieties, including but not limited to napalm (fire), nitro (ice)
- New gamemode: VIP; 1 player from each team becomes a VIP, when they die, the round is over and a new VIP can be chosen, works on all team based maps with it in mapinfo
- Proper CTF reverse mode (instead of switching the flags, players must take their colored flag to the enemy's base), required for supporting 4 team CTF
- Mapping support for toggling CTF flag active status (allows disabling a flag and enabling another, for example)
- Rewritten keyhunt to work better, new features include teleporting keys from void to another player, proper round handling, key passing and vehicle support
- Spectatable player fov (cl_specfov)
- Japanese drink advertisement (sv_cmd supermentalrescue)
- Disco mode (sv_cmd discomode)
- Limited custom model cvars, including ponies (cl_pony), robots (cl_robot) and foxes (cl_damnfurries), fox requires id set in sv_allow_customplayermodel_idlist
- Client side option to enable spawning near teammates (cl_spawn_near_teammate, requires g_spawn_near_teammate)
- Client side option to handle multijump (cl_multijump, needs g_multijump)
- Piggyback mutator; allows riding players (can be disabled with cl_nocarry), also allows riding some monsters, riders can ride players, allowing towers, uses F key (+use)
- Charged minstanex/vaporizer shots, holding primary long enough fires a large radius blast that requires special supercell ammo type, g_balance_vaporizer_charge
- Light editor mutator; allows spawning and editing lights in realtime ingame, saves across map changes (g_editlights), uses cmd editlights commands
- System to link particle effects with CSQC (allows client to customize their effectinfo.txt without worrying about mismatching id lists)
- Red beam when nex is fully charged
- Scripting engine for executing basic QC code ingame (possibly useful for rainbow chat and custom monsters), uses script command
- Client side handling of onslaught generators, improves server performance a bit and allows showing the generator when it explodes
- Some missing scoreboard stats added, including CTF/KH deaths/suicides, scoreboard_extra
- Automatic switching to 3rd person mode in Nexball (cl_eventchase_nexball)
- "Aimbot" crosshair (cl_rumraisin)
- Overkill mutator; players start with a set of 3 overpowered weapons, with custom player and weapon models, spawning at teammates and dodging, superweapons replacing powerups
- RocketMinsta mutator; minstagib mod with explosive minstanex/vaporizer primary, and triple electro secondary team colored shots, giant rocket for charged vaporizer attack
- Team-colored electro bolts
- Client side crouching, which can be enabled by a cvar (cl_crouch)
- Crushing players by standing on their head (g_player_crush)
- Headshots for some weapons (sv_headshot)
- Round-based Onslaught (g_onslaught_point_limit)
- New gamemode: Infection; kill players to 'infect' them with your color, once everyone has been infected, the round is over and colors are reset
- New extra monsters: Afrit (flying fire shooting demon), Demon - Rotfish - Ogre - Scrag - Rottweiler - Vore - Enforcer - Spawn (Quake)
- New regular monster: Creeper (walks up to players and explodes)
- Limited support for custom monster model packages (using _new in model name), also skin based models (monster.mdl_2)
- Support for monster pain sounds and animations
- Pressing use key to enter a vehicle, rather than walking into it (g_vehicles_enter)
- Gravity affected hook (g_balance_grapplehook_gravity)
- Round-based Domination (g_domination_roundbased)
- Improved capturing of control points in Domination (requires players to stand on the control point for a few seconds to capture/neutralize)
- Reverse thrust on jetpack to go down fast while crouching (g_jetpack_reverse_thrust)
- Option to start with mine layer in minstagib (g_minstagib_withmines), for setting traps
- Allow hopping while frozen by only pressing the movement buttons once (instead of requiring double tap) (sv_dodging_frozen_doubletap)
- Automatic voting (for use while AFK), disabled by default (sv_vote_auto)
- Snapping sandbox objects to grid, for easier alignment
- BSP solid sandbox objects, allows detailed models to have proper edge detection, rather than boxes for all, but can lag (g_sandbox_allow_bspsolid)
- Vampire hook which sucks health from attached enemies (g_rm_hook_*)
- Option to always gib enemies, rather than dropping a corpse (g_player_gib_always)
- Rifle Arena mutator; weapon arena with rifle and laser, minor armor/health pickups and fast rifle secondary (g_riflearena)
- Ethereal glow trails for observers (g_observer_glowtrails)
- Assault round switch limit, to make them mode less ongoing after a win
- Wall jumps mutator (g_walljump)
- Special ircmsg command for handling chat from IRC bots in a cleaner way
- /me command for action messages
- Taunts and voices not sent to spectatees
- New command (editmob) for handling monster commands, no more separate commands for spawning, editing and removing
- Special gravity command for votable gravity settings, uses cvar lists
- Support for stuffing commands to all clients
- Possible to show vote and map lists with each result on a separate line rather than all in 1 (lsmaps 1 or vhelp 1)
- Teleporting frozen players to a new spawnpoint if they are pushed into the void
- Secondary regular hook with no swinging, Zelda style
- Lasering hook breaks it
- Option to allow not pulling player while crouching with hook (g_balance_grapplehook_crouchslide)
- g_weaponarena 1 gives same functionality as g_weaponarena all
- Improved Assault scoring which rewards teams instead of single players
- Better CTF capture shield which takes pickups and caps into consideration
- Option to delay returning if flag falls into the void (g_ctf_flag_return_damage)
- Greatly cleaned up onslaught, with proper support for 4 teams, teleporting to control points and client prediction
- Client-side option to enable dodging (still requires sv_dodging)
- Option to use custom weapon sounds on a server (sv_weapons_sounddir)
- Option to use regular item pickup sound on new toys (g_new_toys_use_pickupsound)
- Client prediction for sandbox objects
- Random Vehicles mutator; replaces existing vehicle spawns with a random vehicle (g_random_vehicles)
- Option to kill burn players who fall into lava/slime in minstagib (g_minstagib_damagedbycontents)



Many minor features and fixes (like fixed vehicles in FT, fixed flag passing on maps with multiple flags per team or organized/cleaned up code) were omitted from this list.
To see a complete list of every change, take a look at the Git diffs (a good program to do this is DiffMerge)