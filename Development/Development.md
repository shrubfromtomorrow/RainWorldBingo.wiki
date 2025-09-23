# Welcome to devtown

Bingo Mode is open source (as you can see here) and has been built in a pretty extensible way such that anyone with past experience in C# and even just a touch of RW modding can make modifications and add on to the mod (knowing RW modding isn't even necessary for certain functionalities).
If you would like to develop Bingo, here's how to setup + start.

## Setup

First, fork BingoMode from either Nacu or Shrub's repository, Nacu's main branch will always be that which is deployed to the main workshop, while Shrub's is essentially the nightly version where features are accumulated before being pushed to the main branch.
In general, it's a good idea to talk to Shrub about changes so he can point you to the right spot, merge conflicts are annoying.
Once you have your own copy of BingoMode, clone it locally and also grab the latest release to put in `Program Files (x86)\Steam\steamapps\common\Rain World\RainWorld_Data\StreamingAssets\mods` (or wherever you put RW mods on your machine). Inside the bingomode folder, you should see a plugins folder, if not, you've nested the folders too deep.

Open your clone of Bingo inside your IDE of choice, I would highly recommend Visual Studio because of all the dotnet magic that comes with doing this kind of development, but if you know best, do what works. If you are on Linux, you can still develop bingo, and I trust you are smart enough to figure out how (the csproj is compatible with the dotnet cli, thanks renz).
Once you have Bingo open, you'll notice you are missing a bunch of references. We'll fix that now (just needed to open it up so that the build directory is created. If there isn't a folder `BingoMode\BingoMode\bin\Release`, make it).

Inside the root directory of your BingoMode clone is a batch script, this script finds all of the necessary dependencies and puts them where they need to be, it also creates a symlink between your build output directory and your mod folder in Rain World.
Part of the dependency resolving process involves getting a file called `Assembly-CSharp-nstrip.dll`. This dependency is not found inside your Rain World install and needs to be created through a utility called NStrip (https://github.com/bbepis/NStrip). Just download the .exe release and place it in the base of your BingoMode clone alongside the batch script.

Right click the batch script and run it as an administrator. If you don't like that (justified) you can go and take a look at everything the script does yourself, it is very transparent. It will not run as a non-admin though so you'll have to replicate the steps yourself if you don't want to use the script.

Once the script is done, all of your dependencies will be in place and every time you build, when you relaunch the game, it will have the newest dll without you having to copy the file each time. You should now be good to start development.

Also, make sure that the plugin name and version match in `plugin.cs` and in the `modinfo.json` file inside your Bingo mod folder in your Rain World install before building. And make sure to build once before trying to test Bingo since the symlink explodes your existing plugins folder and contents.

The best place to start development is by creating a challenge of your own, which you can see right below this.


## Challenge Development