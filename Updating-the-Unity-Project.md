# Auto-Updates
Versions 1.2.1 onwards let you automatically update the project inside the Unity Editor.

When launching the project, if Auto-Updates are enabled and a new update is found, you will be prompted to install it. Choosing `No` will disable Auto-Updates.

You can configure Auto-Updates and check for updates via the `CrewBoom -> Preferences` window.

![image](https://github.com/LazyDuchess/LD-CrewBoom/assets/42678262/9d89e211-b691-432b-a0f8-8fdf799b60e2)

Version 1.2.0 doesn't feature Auto-Updates, but you can update the project in the Preferences Window if a new update is available.

# Manual Updates
If you're on a version older than 1.2.0 or simply wish to perform a manual update, you should head to the [Github Releases](https://github.com/LazyDuchess/LD-CrewBoom/releases) tab and download the desired `CrewBoom.Editor-(Version).zip` file.

Simply extract this zip anywhere as normal and copy over your Characters and user assets.

# User Assets
When updating via the Editor, your project's `Assets` folder will be wiped clean, except for the `Characters` and `User` folders - these will remain untouched.

The `User` folder isn't included in the project by default, you can create it yourself under `Assets/User`.

Any user files such as custom shaders or Characters you wish to keep should be put in these folders to avoid deletion.

A special case is the `Dynamic Bones` folder - This folder won't be updated unless it's missing. This is so you can replace the stubbed scripts with working Dynamic Bones scripts, in case you own the package yourself.