_This is a guide for those who want to start their adventure with developing Soldat, intermediate knowledge of the game is required._

# KEY DIFFERENCES 
_(between the current version of the game (1.7.1) and the Open-Source version)_

The source code has changed in many different ways:
- The whole codebase has been refactored, the number of lines of code has been reduced by half. Previously you had to deal with a few units that had over 10,000 lines of code each. A large part of the code was duplicated between the client and the server and a lot of it just wasn't used at all for many years, that's no longer the case.
- Soldat can be now compiled with FreePascal, previously the client was compiled using an obsolete Delphi 7 compiler.
- Fully cross-platform, Soldat can be now compiled to 32/64bit Windows, Linux, macOS, and possibly other systems and processor architectures.
- The old dependencies were replaced by open, well-known libraries such as SDL2, GameNetworkingSockets, OpenAL, PhysFS.

<details>
  <summary>cloc --exclude-dir=3rdparty soldat_opensource/</summary>

```
     178 text files.
     177 unique files.                                          
      18 files ignored.

github.com/AlDanial/cloc v 1.84  T=0.86 s (188.2 files/s, 130524.1 lines/s)
---------------------------------------------------------------------------------------
Language                             files          blank        comment           code
---------------------------------------------------------------------------------------
Pascal                                 119          11535           7016          76412
C/C++ Header                             8           1584           1807           9193
C                                        7            254            209           1929
Markdown                                 5             73              0            567
XML                                      5              0              0            423
Bourne Shell                             9             49             45            143
HTML                                     1             23             45            119
make                                     3             31              0            119
Windows Resource File                    1              5              6             35
Windows Module Definition                2              0              0             19
DOS Batch                                1              0              0              1
---------------------------------------------------------------------------------------
SUM:                                   161          13554           9128          88960
---------------------------------------------------------------------------------------
```
</details>
<details>
  <summary>cloc --exclude-dir=3rdparty soldat_171/</summary>

```
     352 text files.
     338 unique files.                                          
      94 files ignored.

github.com/AlDanial/cloc v 1.84  T=2.59 s (106.8 files/s, 128907.9 lines/s)
-----------------------------------------------------------------------------------
Language                         files          blank        comment           code
-----------------------------------------------------------------------------------
Pascal                             232          33517          60387         220708
C/C++ Header                         5           1695           2179           9748
DOS Batch                           14            277              0           1572
Bourne Again Shell                   6            353            171           1544
HTML                                 3             59             45            748
Bourne Shell                         6            131            125            369
PO File                              1              0              0            138
C                                    2             25              2            101
Windows Resource File                3              4             24             93
XML                                  2              0              0             88
make                                 2             18              1             54
Markdown                             1              3              0              8
-----------------------------------------------------------------------------------
SUM:                               277          36082          62934         235171
-----------------------------------------------------------------------------------
```
</details>

# Changes between 1.7 and 1.8
## GUI Removal

The good-old GUI has been removed due to the fact it was very hard to port it to FreePascal and make it cross-platform. 
We planned to replace it with a game launcher written in a much more acceptable language. Read more about it in [To-do](#to-do)
As for now, you can run the game through a console and control it with [Command&Cvar system](#cvar-system)

## Game file archives

Soldat now loads the base content, maps, mods, and interfaces from file archives, you can read more about this in this [dev-log](https://forums.soldat.pl/index.php?topic=44917.0)

For development and modding purposes, you can set `fs_localmount` to `1` to load files directly from the installation directory. The base game content can be found [here](https://github.com/soldat/base).

## Cvar system

Configuration files have been replaced with a cvar system known from IdTech/Source engines, such a system allows you to implement new game options much faster and in a more systematic way. Configs are loaded on startup from `configs/client.cfg` or `configs/server.cfg`. You can also set cvars using command-line arguments: `./soldat_x64 -log_level 2 -fs_localmount 1 -join 127.0.0.1 23073`

You can access all cvars with `/cvarlist` and commands with `/cmdlist`. To get a value of cvar you do `/cvarname`. To set a value just do `/cvarname value`. 

Units related: `shared/Cvar.pas shared/Command.pas server/ServerCommands.cmd client/ClientCommands.pas`


## Netcode changes

The first change was to split into pieces a gigantic file called Net.pas which had 13 thousand lines of code into several smaller and organized units, thanks to which the work on the code became more readable.

The second change was to remove the old code which had accumulated in the code for years and was not used at all. After this change, more than 6 thousand lines of code were removed while maintaining the same functionality of the game. 

The third change was to replace the libraries responsible for sending and receiving UDP packets. Soldat used different network libraries for the server (Indy10) and the client (NMUDP) - spaghetti code at its finest. 

Our first replacement choice was `Enet` but we found another, much modern library and Soldat now uses [GameNetworkingSockets](https://github.com/ValveSoftware/GameNetworkingSockets) to handle networking, this gives us much better control over "connections" made between the client and the server, reliable messages so important packets won't get lost (which caused a lot of many bugs in the previous version, packet encryptions and many other features.


Units related: `shared/network/*.pas`

## Steam integration

You can read about it [here](https://forums.soldat.pl/index.php?topic=45476.0). I'm not sure how useful it will be for an open-source version, but we included parts of the integration anyway. There's a compiler switch (`-dSTEAM`) to compile a Steam build.

Headers are based on a Steamworks SDK v1.48a. The steam version uses `ISteamNetworkingSockets` interface instead of GameNetworkingSockets library.

Units related: `shared/libs/SteamWrapper/*.pas`

## Misc
- Soldat now uses `OpenAL` for Sound playback.
- Soldat now uses `gettext` for translations. 
- Client-server (aka local game) has been removed. Our plan was to a) start the soldatserver from launcher b) build soldatserver as a library and call it from the client c) Include `Server` unit in the `Client` unit and call it from there.
- Custom FileServer protocol has been replaced with an HTTP-Based solution.
- The demo system has been refactored and also supports server-side demos.


### TO-DO

## GUI
As mentioned earlier, soldat doesn't have a GUI anymore and we planned to build a launcher in another language. Our choice was to use [Electron](https://www.electronjs.org/) and implement a JSON-RPC server in the client/server to control the game seamlessly.

Why Electron? Mainly for two reasons: 
1. You can quickly build a cross-platform application. 
2. We would probably have a better chance of attracting contributors to an HTML/CSS/JS project than Pascal. 

There is also [Ultralight](https://ultralig.ht/), [WebView](https://github.com/zserge/webview)], and a lot more other libraries which can be implemented directly in the game but it would require much more work, you could also replace in-game HUD with these. You can also re-implement the GUI natively once again using [LCL](https://wiki.freepascal.org/LCL) but We don't think that's a good idea for many reasons. 

## Open-source and cheaters


This is a new problem that you will have to solve if you want to release a new version. You'll have to create some mechanism to allow players to connect only from the trusted binaries and make netcode more server authoritative. Right now the server believes almost in everything that the client sends, this is a huge problem when it comes to cheaters, especially when the source code is open to all.

This might require a lot of work because you don't want to lose any of the fast-placed experience which in some way comes from the way of how the netcode is handled now.

## Misc

- Pascalscript doesn't work very well on 64 bit systems, you can try to fix it or replace it with [lape](https://github.com/nielsAD/lape) or move to another scripting language such as Lua or QuickJS.

- Build system needs to be improved, maybe CMake would be a good replacement. Check out [Teeworlds](https://github.com/teeworlds/teeworlds/) how they do it.

- Rcon code should be rewritten with something else than Indy10.


## Proper documentation, testing, etc

This code has not been tested very well, so you'll most likely encounter a lot of bugs.

If you were looking for a well-documented and tested project, you're in the wrong place. There are hardly any comments in the code and there are no unit tests. We hope you can help us change that.


# Developing the game

Useful links:

- [Modern Pascal Guide](https://castle-engine.io/modern_pascal_introduction.html)
- [FreePascal](https://www.freepascal.org)
- [FreePascal docs](https://www.freepascal.org/docs-html/current/user/user.html)

The easiest way to build Soldat is to use Lazarus IDE, however, if you prefer to use your own code editor you can make use of Makefiles located in `server/` and `client/`. You can find build instructions in the README.

On the first startup, the game will create the directory structure and unpack configs to the `build/configs` directory. You can make use of `fs_basepath` and `fs_userpath` cvars to use a shared directory for the client and the server.

Program flow starts within `.lpr` files and then the call is made to `RunServer` procedure in `server/Server.pas` or `StartGame` in `client/Client.pas`. Remember to start the game with `-join 127.0.0.1 23073` to join the server.


The project structure is divided into 4 directories: `client` `shared` `server` `3rdparty` which are pretty self-explanatory ). 
"Most important units":
- `client/Client.pas` main client unit
- `client/ClientGame.pas` and `client/UpdateFrame.pas` - client game loop
- `client/GameRendering.pas` - rendering engine
- `client/GostekRendering.pas` - gostek rendering
- `client/InterfaceGraphics.pas` - HUD/Interface code
- `server/Server.pas` main server unit
- `server/ServerLoop.pas` - server loop
- `shared/Game.pas` contains a few game logic related functions and variables
- `shared/network/Net.pas` main netcode unit, netcode messages are handled in `shared/network/Network*.pas` units
- `shared/mechanics/Control.pas` contains movement logic
- `shared/mechanics/Bullets.pas` contains bullets physics/hit detection/dmg calculation
- `shared/mechanics/Sprites.pas` contains gostek(player) physics and game logic
- `shared/mechanics/Things.pas` contains objects logic (medkits etc)
- `shared/mechanics/Sparks.pas` contains particles system
- `shared/mechanics/Weapons.pas` contains weapons data
- `shared/mechanics/PolyMap.pas` and `shared/mechanics/MapFile.pas`  contains map data
- `shared/mechanics/Anims.pas` `shared/mechanics/Parts.pas` Animations and Particles system


Good luck and have fun developing this project!

### Forks, clones and reimplementations

- [Soldank](https://github.com/helloer/soldank) - Soldat clone written in Rust
