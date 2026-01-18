There are several important notes on making your first MyriadLoader mod.

Upon installing MyriadLoader, there will be some additional folders in your main Star of Providence folder.
On Windows with Steam the default path is `C:\Program Files (x86)\Steam\steamapps\common\Star of Providence`

Enter the MyriadLoader folder, go into the Mods folder, and create a folder with the name of your mod.

In the folder you've named, create a text file, and change its name and file extension to `main.lua`.
Go to your lua file with an IDE of your choice. (e.g. Visual Studio Code, ZeroBrane Studio etc.)
Create two functions which are necessary for _every_ MyriadLoader mod, `mod_load()` and `mod_unload()`

You are now free to add content to Star of Providence like enemies and bosses, as well as add custom rooms.
For every separate file you create, make sure to put it in your `mod_load()` function by adding a `require(path to the file, starting from your mod folder)` function to it.