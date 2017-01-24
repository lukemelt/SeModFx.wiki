#SeModFx Framework Wiki

###What is SeModFx?
SeModFx is a plugin module for the game [SpaceEngineers](http://www.spaceengineersgame.com/).  It utilizes the IPlugin model of the game to provide extensions to the Mod interfaces provided to Mod developers.  The framework offers many features to help developers extend the game as well as interact with code from other Mods.  

##Overview
SeModFx was started as a derived version of SeServerExtender project, but is now a totally independent project. SeServerExtender was more intended to provide an independent framework (last I used it) around the game object model.  The SeModFx framework exposes existing extensibility points in the VRage and Sandbox system, rather than providing alternative ways.  For example, the ObjectBuilder and Definition system are fully exposed to mods.  This enables custom save content as well as custom definition files to be provided without each mod having to write their own code for it. 

###SeModFx Features Overview
+ Shared Types and Inter-Mod assembly references
+ Custom Definitions to extend or create new definition data for the game
+ Custom ObjectBuilders to allow extension of the Sector and Checkpoint data in the game 
+ Custom EntityComponent can be added to any entity in the game (similar to the GameLogic components used by vanilla mods)
+ Declarative Network support using built in network topology code (no separate network logic)
+ Custom HUD elements can be added to the GUI
+ Customize and share the TerminalAction/TerminalControl (and extend/hide built in ones)
+ Customized compiler options for Mod assemblies
+ ConsumableItem support

###SeModFx Future Planned features
+ Custom UI Screens and controls
+ Custom Terminal Controls
+ Custom World Missions (non-scenario mode)
+ Replace in-game scripts blocks with LUA

For more detailed information, please see the [[Main FAQ|FAQ]] and [[Help Topics|HelpTopics]] section.