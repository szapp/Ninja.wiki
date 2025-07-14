<div align="center">

![Ninja](https://github.com/szapp/Ninja/assets/20203034/adff73c7-a449-4a4c-8e80-0540deb67e6f)  
Ninja introduces the possibility of true modular modifications for the  
video game series Gothic.  
<kbd>Gothic</kbd> <kbd>Gothic Sequel</kbd> <kbd>Gothic 2</kbd> <kbd>Gothic 2 NotR</kbd>


[![Build status](https://github.com/szapp/Ninja/actions/workflows/build.yml/badge.svg?branch=master)](https://github.com/szapp/Ninja/actions/workflows/build.yml)
[![Documentation](https://img.shields.io/badge/docs-wiki-blue)](https://github.com/szapp/Ninja/wiki)
[![GitHub release](https://img.shields.io/github/v/release/szapp/Ninja.svg)](https://github.com/szapp/Ninja/releases/latest)
[![Support on Ko-fi](https://img.shields.io/badge/ko--fi-support-ff586e?logo=kofi&logoColor=white)](https://ko-fi.com/szapp)
[![Combined downloads](https://api.szapp.de/downloads/ninja/total/badge)](https://github.com/szapp/Ninja/wiki#user-content-downloads)  
[![World of Gothic](https://raw.githubusercontent.com/szapp/patch-template/main/.github/actions/initialization/badges/wog.svg)](https://www.worldofgothic.de/dl/download_652.htm)
[![Spine](https://raw.githubusercontent.com/szapp/patch-template/main/.github/actions/initialization/badges/spine.svg)](https://clockwork-origins.com/spine)
[![Steam Gothic 1](https://img.shields.io/badge/steam-Gothic%201-2a3f5a?logo=steam&labelColor=1b2838)](https://steamcommunity.com/sharedfiles/filedetails/?id=2786936496)
[![Steam Gothic 2](https://img.shields.io/badge/steam-Gothic%202-2a3f5a?logo=steam&labelColor=1b2838)](https://steamcommunity.com/sharedfiles/filedetails/?id=2786910489)

This documentation is written primarily for patch developers.  
**Relevant chapters for players can be found [[here|For-Players#wiki-content]].**

Looking for [Toolkit](https://github.com/szapp/Toolkit)?  
&nbsp;</div>

<div align="center">
<table width="100%">
<td align="left">

[[Introduction|Introduction#wiki-wrapper]]  
 &nbsp; &nbsp; [[Virtual Disk File System (VDFS)|Introduction#virtual-disk-file-system-vdfs]]  
 &nbsp; &nbsp; [[Formats|Introduction#formats]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Single File Formats|Introduction#single-file-formats]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Collected File Formats|Introduction#collected-file-formats]]  
 &nbsp; &nbsp; [[Limitations to Overcome|Introduction#limitations-to-overcome]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Scripts|Introduction#scripts]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Animations|Introduction#animations]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Output Units|Introduction#output-units]]

[[Solution|Solution#wiki-wrapper]]  
 &nbsp; &nbsp; [[Implementation|Solution#implementation]]  
 &nbsp; &nbsp; [[Patch Structure|Solution#patch-structure]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[VDF File Tree|Solution#vdf-file-tree]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[VDF Header|Solution#vdf-header]]  
 &nbsp; &nbsp; [[Patch Template|Solution#patch-template]]  
 &nbsp; &nbsp; [[Patch Validator|Solution#patch-validator]]  
 &nbsp; &nbsp; [[Inter-Game Compatibility|Solution#inter-game-compatibility]]

[[Inject Changes|Inject-Changes#wiki-wrapper]]  
 &nbsp; &nbsp; [[Daedalus Scripts|Inject-Changes#daedalus-scripts]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Overwriting Symbols|Inject-Changes#overwriting-symbols]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Naming Conventions|Inject-Changes#naming-conventions]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Preserved Symbols|Inject-Changes#preserved-symbols]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Initialization Functions|Inject-Changes#content-initialization-functions]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Init_Global|Inject-Changes#init_global]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Menu Creation|Inject-Changes#menu-creation]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Ikarus and LeGo|Inject-Changes#ikarus-and-lego]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Initializing LeGo|Inject-Changes#initializing-lego]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[Modifications to LeGo|Inject-Changes#modifications-to-lego]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[PermMem and Handles|Inject-Changes#permmem-and-handles]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Daedalus Hooks|Inject-Changes#daedalus-hooks]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Inserting NPC|Inject-Changes#inserting-npc]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Disallow Saving|Inject-Changes#disallow-saving]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Helper Symbols|Inject-Changes#helper-symbols]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_VERSION|Inject-Changes#ninja_version]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_MODNAME|Inject-Changes#ninja_modname]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_PATCHES|Inject-Changes#ninja_patches]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_SYMBOLS_START|Inject-Changes#ninja_symbols_start]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_ID_PATCHNAME|Inject-Changes#ninja_id_patchname]]  
 &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; &nbsp; [[NINJA_SYMBOLS…PATCHNAME|Inject-Changes#ninja_symbols_startend_patchname]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Common Symbols|Inject-Changes#common-symbols]]  
 &nbsp; &nbsp; &nbsp; &nbsp; [[Localization|Inject-Changes#localization]]  
 &nbsp; &nbsp; [[Animations and Armor|Inject-Changes#animations-and-armor]]  
 &nbsp; &nbsp; [[Output Units|Inject-Changes#output-units]]

[[Other Mechanics|Other-Mechanics#wiki-wrapper]]  
 &nbsp; &nbsp; [[Remove Invalid NPC|Other-Mechanics#remove-invalid-npc]]  
 &nbsp; &nbsp; [[Safety Checks in Externals|Other-Mechanics#safety-checks-in-externals]]  
 &nbsp; &nbsp; [[Preserve Integer Variables|Other-Mechanics#preserve-integer-variables]]  
 &nbsp; &nbsp; [[Detect zSpy|Other-Mechanics#detect-zspy]]  
 &nbsp; &nbsp; [[Incompatibility List for Mods|Other-Mechanics#incompatibility-list-for-mods]]

[[Technical Details|Technical-Details#wiki-wrapper]]

[[Applications and Examples|Applications and Examples#wiki-wrapper]]  
 &nbsp; &nbsp; [[Add New NPC|Applications-and-Examples#add-new-npc]]  
 &nbsp; &nbsp; [[Set AI Variables|Applications-and-Examples#set-ai-variables]]  
 &nbsp; &nbsp; [[Add New Dialogs|Applications-and-Examples#add-new-dialogs]]  
 &nbsp; &nbsp; [[Add New Spells|Applications-and-Examples#add-new-spells]]  
 &nbsp; &nbsp; [[Add New World|Applications-and-Examples#add-new-world]]  
 &nbsp; &nbsp; [[Translation Patch|Applications-and-Examples#translation-patch]]

[[Debugging|Debugging#wiki-wrapper]]  
 &nbsp; &nbsp; [[Console|Debugging#Console]]  
 &nbsp; &nbsp; [[Logging|Debugging#Logging]]

<a href="Installation-(EN)#wiki-wrapper">Installation</a> <a href="Installation-(EN)#wiki-wrapper"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Installation-(DE)#wiki-wrapper"><img src="media/flagDE.png" alt="" height="11px"/></a>  
 &nbsp; &nbsp; <a href="Installation-(EN)#requirements">Requirements</a> <a href="Installation-(EN)#requirements"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Installation-(DE)#anforderungen"><img src="media/flagDE.png" alt="" height="11px"/></a>  
 &nbsp; &nbsp; <a href="Installation-(EN)#installation-instructions">Instructions</a> <a href="Installation-(EN)#installation-instructions"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Installation-(DE)#installationsanleitung"><img src="media/flagDE.png" alt="" height="11px"/></a>

<a href="Troubleshooting-(EN)#wiki-wrapper">Troubleshooting</a> <a href="Troubleshooting-(EN)#wiki-wrapper"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Troubleshooting-(DE)#wiki-wrapper"><img src="media/flagDE.png" alt="" height="11px"/></a>  
 &nbsp; &nbsp; <a href="Troubleshooting-(EN)#confirm-that-ninja-is-active">Is Ninja Active</a> <a href="Troubleshooting-(EN)#confirm-that-ninja-is-active"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Troubleshooting-(DE)#kontrollieren-ob-ninja-aktiviert-ist"><img src="media/flagDE.png" alt="" height="11px"/></a>  
 &nbsp; &nbsp; <a href="Troubleshooting-(EN)#confirm-that-a-patch-is-loaded">Is Patch Loaded</a> <a href="Troubleshooting-(EN)#confirm-that-a-patch-is-loaded"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Troubleshooting-(DE)#kontrollieren-ob-ein-patch-geladen-ist"><img src="media/flagDE.png" alt="" height="11px"/></a>  
 &nbsp; &nbsp; <a href="Troubleshooting-(EN)#error-messages">Error Messages</a> <a href="Troubleshooting-(EN)#error-messages"><img src="media/flagEN.png" alt="" height="11px"/></a> <a href="Troubleshooting-(DE)#fehlermeldungen"><img src="media/flagDE.png" alt="" height="11px"/></a>

[Download](../releases)

[[Checksums|Checksums#wiki-wrapper]]  
 &nbsp; &nbsp; [[Setup|Checksums#setup]]  
 &nbsp; &nbsp; [[In-Game|Checksums#in-game]]

[[Changelog|Changelog#wiki-wrapper]]

[Support this project](https://ko-fi.com/szapp) &nbsp;<img src="media/kofi1.png" alt="" height="15pt" />

[[Acknowledgements|Acknowledgements#wiki-wrapper]]

[[Contact and Discussion|Contact-and-Discussion#wiki-wrapper]]</td></table>


<a id="downloads" name="downloads" />
&nbsp;

&nbsp;

# Over a quarter million downloads!

🎉 **Ninja has surpassed 300,000 downloads** 🎉  
[![Combined downloads](https://api.szapp.de/downloads/ninja/total/badge)](#)

And that's only counting the downloads of the official channels.

[![GitHub](https://img.shields.io/github/downloads/szapp/Ninja/total?logo=github&label=github)](https://github.com/szapp/Ninja/releases)  
[![Steam Gothic 1](https://img.shields.io/steam/downloads/2786936496?logo=steam&label=steam%3A%20gothic%201)](https://steamcommunity.com/sharedfiles/filedetails/?id=2786936496)  
[![Steam Gothic 2](https://img.shields.io/steam/downloads/2786910489?logo=steam&label=steam%3A%20gothic%202)](https://steamcommunity.com/sharedfiles/filedetails/?id=2786910489)  
[![World of Gothic](https://api.szapp.de/downloads/ninja/wog/badge?logo=wog&label=world%20of%20gothic)](https://www.worldofgothic.de/dl/download_652.htm)  
[![Spine](https://api.szapp.de/downloads/ninja/spine/badge?logo=spine&label=spine)](https://clockwork-origins.com/spine)  

</div>