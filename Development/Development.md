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

Let's start with an example: `BingoDodgeNootChallenge.cs`. 

All challenges are contained in `BingoChallenges/`. All of these challenges are also inside the `BingoMode.BingoChallenges` namespace, as you can see near the top of `DodgeNoot`. After the namespace is the using declaration for `ChallengeHooks`, regardless of if your challenge does any hooking, you will want this to simplify `SettingBox` declarations.
At the start of most (if not all) challenges is a `Randomizer` class. We'll skip this for now because it's not really my territory and not necessary for creating a challenge. 

Below the Randomizer you will see the actual class declaration for the challenge. Every Bingo challenge is a child of the `BingoChallenge` class which you can find the source for in `BingoChallenge.cs` alongside every other challenge (`BingoChallenge` is itself also a child of `Challenge`, the challenge class that Expedition creates).

Each challenge is made up of a few fields that hold data pertaining to the challenge instance or a configurable `SettingBox<T>` that is exposed for user to configure in the board creation stage (and also holds challenge data), as well as many functions that are either overrides of `Expedition.Challenge` or `BingoChallenge`.

### Fields
`DodgeNoot` has only two fields, an `amount` and a tracker for the `current` dodges. `amount` is a variable that users should be able to control when creating a new board and so rather than being a simple `int`, it is an `int` wrapped in a `SettingBox`.

If we take the most extreme example of this field type separation, we can use `BingoKillChallenge.cs`. `Kill` has the most modifiers of any challenge and so has many many `SettingBox` fields of different types. There's the `crit`, or creature, that is a configurable `string`, the `amount`, and `int` similar to `DodgeNoot`, and several `bool`s for if the goal needs to be completed in `oneCycle` or by `deathPit`. 
You can see the non-`SettingBox` field in `Kill` is the `current` kills, just like `DodgeNoot`. In an ideal world, anything relating to the conditions for completing the challenge should be a `SettingBox` and only progression should be tracked in primitive fields.

One final example I want to pull from to illustrate fields is in `BingoEchoChallenge.cs`:
In addition to the `current` tracker as well as the standard configurables, there is a `List<string>` that is not configurable. This `List` tracks the collected echoes so far in the challenge instance and acts much in a similar way to `current` as it can be used to determine goal progress within that challenge. Other, more complex, datatypes can be used here as well, if you need to always have an existing list of something and need to correlate another piece of data with it, you might declare a `Dictionary`, or any other kind of collection.

In general, these fields are where you keep progression data for this specific challenge as well as information that inhibits progression for some criteria.

### Constructing
After you've defined your fields, you need to initiate all of your blank fields.
Looking into `DodgeNoot` again, you can see an incredibly simple constructor:
```C#
public BingoDodgeNootChallenge()
{
	amount = new(0, "Amount", 0);
}
```
Here we are creating a blank `SettingBox` (the source for this can be found at the top of `ChallengeHooks.cs`). 
This uses fancy new C# language things and is just a compressed version of `amount = new SettingBox(0, "Amount", 0);` if that helps comprehension at all.

The first field is the value by default, since we want this to be our empty `amount`, it would be set to 0, you can imagine doing the same for any primitive and using an empty `string` for any `string`. The next field is the name of the `SettingBox`, this is the user visible name for this configurable so name it appropriately. Finally we set the index, I do not believe this has any bearing on anything in Bingo, but by convention try to increment it by one for each field.

If you have any other datatypes in your fields, make sure to initialize them to their empty defaults. I don't set `current` to 0 in `DodgeNoot` because that's what an `int` is by default but it's always good practice to do so.

### Description

