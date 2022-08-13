# Starting a server

Running `opensoldatserver` without any arguments will run a CTF server without any bots.

Some options you might want to set are `sv_gamemode` to set the game mode and `bots_random_alpha`, `bots_random_bravo`, and `bots_random_noteam` to set the number of bots.

For example, to run a rambo match with 5 bots and an admin password, start the OpenSoldat server as
```
opensoldatserver -sv_gamemode 4 -bots_random_noteam 5 -sv_adminpassword supersecret
```
You also may want to create a server.cfg file for setting these options. See [Configuration](#configuration).
# Firewall rules

OpenSoldat requires two ports. One for gameplay and one for serving mods and maps. Make sure to allow traffic on UDP 23073 for the game play and optionally TCP 23083 for the file server.

# Configuration

These options can only be set as an argument on the command-line
| Option | Default value | Description |
|--------|---------------|-------------|
| fs_basepath | `''` | Path to base game directory |
| fs_userpath | `''` | Path to user game directory |

If not set, both the base and user game directory will be set to the directory where the opensoldatserver executable is. The base game directory is the location where soldat.smod can be found. The user game directory is where the configs, demos, logs, maps, mods, and scripts are expected to be found.

The following options can be set in `configs/server.cfg` or given as a command-line argument

| Option | Default value | Description |
|--------|---------------|-------------|
| log_level | `LEVEL_OFF` | Sets log level |
| log_enable | `False` | Enables logging to file |
| log_filesupdate | `3600` | How often the log files should be updated in ticks (60 ticks = 1 second) |
| log_timestamp | `False` | Enables/Disables timestamps in console |
| fs_mod | `''` | File name of mod placed in mods directory (without .smod extension) |
| demo_autorecord | `False` | Auto record demos |
| sv_respawntime | `360` | Respawn time in ticks (60 ticks = 1 second) |
| sv_respawntime_minwave | `120` | Min wave respawn time in ticks (60 ticks = 1 second) |
| sv_respawntime_maxwave | `240` | Max wave respawn time in ticks (60 ticks = 1 second) |
| sv_dm_limit | `30` | Deathmatch point limit |
| sv_pm_limit | `30` | Pointmatch point limit |
| sv_tm_limit | `60` | Teammatch point limit |
| sv_rm_limit | `30` | Rambomatch point limit |
| sv_inf_limit | `90` | Infiltration point limit |
| sv_inf_bluelimit | `5` | Infiltration: Time for blue team to get points in seconds |
| sv_htf_limit | `80` | Hold the Flag point limit |
| sv_htf_pointstime | `5` | Hold The Flag points time |
| sv_ctf_limit | `10` | Capture the Flag point limit |
| sv_bonus_frequency | `0` | The interval of bonuses occurring ingame. |
| sv_bonus_flamer | `False` | Flamer bonus availability |
| sv_bonus_predator | `False` | Predator bonus availability |
| sv_bonus_berserker | `False` | Berserker bonus availability |
| sv_bonus_vest | `False` | Bulletproof Vest bonus availability |
| sv_bonus_cluster | `False` | Cluster Grenades bonus availability |
| sv_stationaryguns | `False` | Enables/disables Stationary Guns ingame. |
| sv_password | `''` | Sets game password |
| sv_adminpassword | `''` | Sets admin password |
| sv_maxplayers | `24` | Max number of players that can play on server |
| sv_maxspectators | `10` | Sets the limit of spectators |
| sv_spectatorchat | `True` | Enables/disables spectators chat |
| sv_greeting | `'Welcome'` | First greeting message |
| sv_greeting2 | `''` | Second greeting message |
| sv_greeting3 | `''` | Third greeting message |
| sv_minping | `0` | The minimum ping a player must have to play in your server |
| sv_maxping | `400` | The maximum ping a player can have to play in your server |
| sv_votepercent | `60` | Percentage of players in favor of a map/kick vote to let it pass |
| sv_lockedmode | `False` | When Locked Mode is enabled, admins will not be able to type /loadcon, /password or /maxplayers |
| sv_pidfilename | `'opensoldatserver.pid'` | Sets the Process ID file name |
| sv_maplist | `'mapslist.txt'` | Sets the name of maplist file |
| sv_lobby | `False` | Enables/Disables registering in lobby |
| sv_lobbyurl | `'http://api.soldat.pl:443'` | URL of the lobby server |
| sv_steamonly | `False` | Enables/Disables steam only mode |
| sv_warnings_flood | `4` | How many warnings someone who is flooding the server gets before getting kicked for 20 minutes |
| sv_warnings_ping | `10` | How many warnings someone who has a ping outside the required values above gets before being kicked for 15 minutes |
| sv_warnings_votecheat | `8` | How many warnings someone gets before determining that they are automatically vote kicked |
| sv_warnings_knifecheat | `14` | How many warnings someone gets before determining that they are using a knife cheat |
| sv_warnings_tk | `5` | Number of teamkills that needs to be done before a temporary ban is handed out |
| sv_anticheatkick | `False` | Enables/Disables anti cheat kicks |
| sv_punishtk | `False` | Enables/disables the built-in TK punish feature |
| sv_botbalance | `False` | Whether or not bots should count as players in the team balance |
| sv_echokills | `False` | Echoes kills done to the admin console |
| sv_antimassflag | `True` |  |
| sv_healthcooldown | 2 | Amount of time (in seconds) a player needs to wait before he''s able to pick up a second medikit. Use 0 to disable |
| sv_teamcolors | `True` | Overwrites shirt color in team games |
| net_port | `23073` | The port your server runs on, and player have to connect to |
| net_ip | `'0.0.0.0'` | Binds server ports to specific ip address |
| net_adminip | `'0.0.0.0'` | Binds admin port to specific ip address |
| net_lan | `0` | Set to 1 to set server to LAN mode |
| net_compression | `True` | Enables/Disables compression of packets |
| net_allowdownload | `True` | Enables/Disables file transfers |
| net_maxconnections | `10` | Maximum number of simultaneous file transfer connections |
| net_maxadminconnections | `20` | Maximum number of admin connections |
| net_rcon_limit | `5` | Limits the rate of admin connection attempts per second |
| net_rcon_burst | `10` | Limits the burst rate of admin connection attempts per second |
| net_floodingpacketslan | `80` | When running on a LAN, controls how many packets should be considered flooding |
| net_floodingpacketsinternet | `42` | When running on the Internet, controls how many packets should be considered flooding |
| net_t1_snapshot | `35` | How often to send sprite snapshot packets on the internet in ticks (60 ticks = 1 second) |
| net_t1_majorsnapshot | `19` | How often to send major sprite snapshot packets on the internet in ticks (60 ticks = 1 second) |
| net_t1_deadsnapshot | `50` | How often to send dead sprite snapshot packets on the internet in ticks (60 ticks = 1 second) |
| net_t1_heartbeat | `135` | How often to send heartbeat packets on the internet in ticks (60 ticks = 1 second) |
| net_t1_delta | `4` | How often to send bot sprite deltas on the internet in ticks (60 ticks = 1 second) |
| net_t1_ping | `21` | How often to send ping packets on the internet in ticks (60 ticks = 1 second) |
| net_t1_thingsnapshot | `31` | How often to send thing snapshot packets on the internet in ticks (60 ticks = 1 second) |
| bots_random_noteam | `0` | Number of bots in DM, PM and RM modes |
| bots_random_alpha | `0` | Number of bots on Alpha in INF, CTF, HTF, PM and TM |
| bots_random_bravo | `0` | Number of bots on Bravo in INF, CTF, HTF, PM and TM |
| bots_random_charlie | `0` | Number of bots on Charlie in INF, CTF, HTF, PM and TM. |
| bots_random_delta | `0` | Number of bots on Delta in INF, CTF, HTF, PM and TM |
| bots_difficulty | `100` | Sets the skill level of the bots: 300=stupid, 200=poor, 100=normal, 50=hard, 10=impossible |
| bots_chat | `True` | Enables/disables bots chatting |
| sc_enable | `True` | Enables/Disables scripting |
| sc_onscriptcrash | `'ignore'` | What action to take when a script crashes. Available parameters are recompile, shutdown, ignore and disable |
| sc_safemode | `False` | Enables/Disables Safe Mode for Scripts |
| sc_allowdlls | `False` | Enables/Disables loading external dlls |
| sc_sandboxed | `2` | ScriptCore global sandbox level  |
| sc_defines | `''` | ScriptCore global defines (comma separated) |
| sc_searchpaths | `''` | ScriptCore global search paths (comma separated) |
| fileserver_enable | `True` | Enables/Disables built-in fileserver |
| fileserver_port | `0` | Binds fileserver to specific port |
| fileserver_ip | `'0.0.0.0'` | Binds fileserver to specific ip address |
| sv_gamemode | `3` | Sets the gamemode. The values are `0` = Death match, `1` = Point match, `2` = Team match, `3` = Capture the flag, `4` = Rambo, `5` = Infinite, and `6` = Hold the fort |
| sv_friendlyfire | `False` | Enables friendly fire |
| sv_timelimit | `36000` | Time limit of map |
| sv_maxgrenades | `2` | Sets the max number of grenades a player can carry |
| sv_bullettime | `False` | Enables/disables the Bullet Time effect on server |
| sv_sniperline | `False` | Enables/disables the Sniper Line on server |
| sv_balanceteams | `False` | Enables/disables team balancing |
| sv_guns_collide | `False` | Enables colliding guns |
| sv_kits_collide | `False` | Enables colliding kits |
| sv_survivalmode | `False` | Enables survival mode |
| sv_survivalmode_antispy | `False` | Enables anti spy chat in survival mode |
| sv_survivalmode_clearweapons | `False` | Clear weapons in between survivalmode rounds |
| sv_realisticmode | `False` | Enables realistic mode |
| sv_advancemode | `False` | Enables advance mode |
| sv_advancemode_amount | `2` | Number of kills required in Advance Mode to gain a weapon. |
| sv_minimap | `False` | Enables/disables minimap |
| sv_advancedspectator | `True` | Enables/disables advanced spectator mode |
| sv_radio | `False` | Enables/disables radio chat |
| sv_info | `''` | A website or e-mail address, or any other short text describing your server |
| sv_gravity | `0.06` | Gravity |
| sv_hostname | `'OpenSoldat Server'` | Name of the server |
| sv_website | `''` | Server website |
| sv_killlimit | `10` | Game point limit |
| sv_downloadurl | `''` | URL from which clients can download missing assets |
| sv_pure | `False` | Requires clients to use the same game files (.smod) as the server |

# Running a server using SystemD (Linux)
Create a user that the server will run as. Here we use `opensoldat`
```
adduser -m opensoldat
```
Save a file as `/etc/systemd/system/opensoldat.service` containing the following:
```
[Unit]
Description=OpenSoldat server
After=network.target

[Service]
ExecStart=/opt/opensoldat/bin/opensoldatserver -fs_userpath /etc/opensoldat
Restart=on-failure
User=opensoldat

[Install]
WantedBy=multi-user.target
EOF
```
You may have to adjust the path for `/opt/opensoldat/bin/opensoldatserver`, depending on where you installed opensoldat.

Prepare the configuration by placing `server.cfg` in `/etc/opensoldat/configs/`. Make sure that `/etc/opensoldat` is writable by the opensoldat user you created earlier.

Finally get SystemD to load the new service:
```
systemctl daemon-reload
```
And then start it
```
systemctl start opensoldat
```
And optionally, enable it to start on boot
```
systemctl enable opensoldat
```
