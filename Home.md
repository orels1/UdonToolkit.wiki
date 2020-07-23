Udon Toolkit is a project aimed at simplifying usage of Udon by providing a set of easy to use purpose-built behaviours, from generic triggers and actions, to more complete systems like Key Items, Cabinet Drawers, etc.

This also includes a system of attributes that allow you to utilize the same UI elements when building your own behaviours!

If you find that something is broken or works not as you would expect - please ping me in the [discord server](https://discord.com/invite/fR869XP), or better - create a [new issue](https://github.com/orels1/UdonToolkit/issues/new).

## Requirements

- [VRC SDK3 with Udon](https://vrchat.com/home/download)
- [Udon Sharp Compiler](https://github.com/Merlin-san/UdonSharp)

## Installation

- Grab the latest package [from releases](https://github.com/orels1/UdonToolkit/releases/tag/v0.1.1)
- Import it into the project

> It is required to use the default path as for now asset paths are hardcoded

## How to use

- Find a behaviour you need in the list on the right
- Select a Game Object you want to use (or make a new one)
- Click `Add Component` and type the name of a Behaviour, you should see a corresponding controller in the list. So for `Universal Action` a `Universal Action Controller` should pop up
- A new component with all the corresponding UI and parameters should appear, alongside an Udon Behaviour component that has a behaviour already attached.
- If its your first time using Udon Toolkit, you might want to click "Compile All Behaviours", after that you can leave the Udon Behaviour component alone, you will only ever need to interact with the custom Controller UI if everything works as expected

> **Tip**: You can click on the small blue book icon on the Controller component to open the docs for that particular controller

## Known Issues

- Prefabs are fundamentally broken in Udon as of July 2020. Toolkit will show a warning if you will try to use a prefab, it is **highly recommended** to unpack the prefab before editing anything, as values can just reset to whatever they were before when entering play mode

## UI System

UdonToolkit is not just a set of prebuilt behaviours, but also a UI system built using Unity's Custom Property Drawers and Attributes that allows you to quickly create user friendly UI. It also manages all of the data syncing behind the scenes. You can [read more here](https://github.com/orels1/UdonToolkit/wiki/Create-Your-Own).

## Thanks

- To VRC Team for making Udon which actually made me learn C# and Unity Editor Tools development
- To Merlin for making [Udon Sharp](https://github.com/Merlin-san/UdonSharp) without which none of this would've been possible
