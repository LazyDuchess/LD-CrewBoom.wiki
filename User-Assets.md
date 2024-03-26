When updating via the Editor, your project's `Assets` folder will be wiped clean, except for the `Characters` and `User` folders - these will remain untouched.

The `User` folder isn't included in the project by default, you can create it yourself under `Assets/User`.

Any user files such as custom shaders or Characters you wish to keep should be put in these folders to avoid deletion.

A special case is the `Dynamic Bones` folder - This folder won't be updated unless it's missing. This is so you can replace the stubbed scripts with working Dynamic Bones scripts, in case you own the package yourself.