# Welcome to devtown

Bingo is open source (as you can see here) and has been built in a pretty extensible way such that anyone with past experience in C# and even just a touch of RW modding can make modifications and add on to the mod (knowing RW modding isn't even necessary for certain functionalities).
If you would like to develop Bingo, here's how to setup + start.

## Setup

First, fork Bingo from or Shrub's repository (use the nightly branch to be up to date).
In general, it's a good idea to talk to Shrub about changes so he can point you to the right spot, merge conflicts are annoying.
Once you have your own copy of Bingo, clone it locally.

Inside the root directory of your Bingo clone is a batch script, this script finds all of the necessary dependencies and puts them where they need to be, it also creates a symlink between your local mod copy and your mod folder in Rain World.
Part of the dependency resolving process involves getting a file called `Assembly-CSharp-nstrip.dll`. This dependency is not found inside your Rain World install and needs to be created through a utility called NStrip (https://github.com/bbepis/NStrip). Just download the .exe release and place it in the base of your Bingo clone alongside the batch script.

Right click the batch script and run it as an administrator. If you don't like that (justified) you can go and take a look at everything the script does yourself, it is very transparent. It will not run as a non-admin though so you'll have to replicate the steps yourself if you don't want to use the script.

Once the script is done, all of your dependencies will be in place and every time you build or change your local mod copy, when you relaunch the game, it will have the newest changes without you having to copy the file each time. You should now be good to start development.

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

### ConstructPhrase
This method is an override of `Challenge.UpdateDescription` from Expedition. 
It updates the `description` `string` that all challenges have. `description` is used as the text that appears when hovering goals in the bingo board.

The implementation for updating this description is pretty inconsistent throughout bingo but there's a few general ideas. Make sure to always pass the full string through `ChallengeTools.IGT.Translate()` so that translation strings can be matched. In general, the fields to be replaced have a template in angle brackets and then `.Replace()` is called on the string. You can also use formatted strings or anything else you want to. Just make sure that for any fields you substitute in that are strings, you pass those strings through the translator as well to make lives easier.
This intelligent use of translation calls is incredibly important for goals with many fields, if there's 3 fields, each with 3 options, that's 27 individual strings that need translating. If instead you translate the template string and then translate all of the replacement strings, you only need 10 translations (1 for the base, 3 for each option). 
For something like the `Kill` challenge, you can have hundreds of individual combinations, so translating substrings is incredibly important.

Regardless of how you eventually set `description`, make sure to call `base.UpdateDescription()` at the end.

### ConstructPhrase
A `Phrase` is a custom bingo datatype, the source for which can be found in `ChallengeDisplay.cs`. A `Phrase` is essentially the composition that makes up a bingo square's visual representation on a bingo board.
Thanks to the awesomeness of Gzethicus, `Phrase` construction is dead simple and really only requires knowing a few key pieces of information.

A new `Phrase` can be constructed with a 2D array, where each subarray is a list of UI elements.
The main elements and functions you need to know are:
1. `new Icon()` the core of this is that the string you pass as an argument is an `FSprite` that is used in the UI. You can find these `FSprites` either from asset ripping rain world and looking at the spritesheets or by checking Bingo's spritesheet (which is a good intro to these sprite conventions). Bingo's sprites are found in the actual modfolder in Rain World (`atlases/`) where `bingoicons.png` is the atlas and `bingoicons.txt` contains the definitions for the sprites, most importantly their names and pixel locations on the spritesheet. Finding the right sprite without having to create a new one in your `Phrase` composition is an art in itself and it is a good idea to get familiar with the spritenames you see in other `Phrase`s.
2. `Icon.FromEntityName()` this returns an `Icon` but rather than manually declaring the input string, Bingo has some special magic to find it from the name of the entity, you can pass items and creatures as well as some other special things into this, have a look at the references to this function in the bingo code.
3. `new Counter()` this creates a new `Counter` (shocker) the first argument is the value that will be updated on progress (like `current` for `DodgeNoot` and many others) and the second argument is the total (like `amount` for `DodgeNoot` and many others. Keep in mind that you will need the `.Value` field in order to get the wrapped type as `amount` is usually a `SettingBox`)

How you organize a `Phrase` is entirely up to you, but try to keep within established conventions to improve quick readability (this includes reusing sprites when possible). 
If you have a modifier that should only conditionally be in the `Phrase`, like `oneCycle`, you can use an if test and `InsertWord()` called on the constructed `Phrase`.

This method returns a `Phrase` so make sure to return what you create.

### ChallengeName
One of the simpler functions, this method returns the `string` that is used in the challenge selection menu, make sure to translate this.

### Duplicable
At this point, the order of methods is not consistent, I'll stick with my ideal order.

This method returns a `bool` that is used to allow repeats of the same challenge. When a new challenge is made, it'll go through all of the existing challenges and be tested for duplicability. So for example, if you already have a `Kill` challenge on the board and a new one has been called to generate, it will check all other challenges (including the existing `Kill` challenge) and only be added if all of the `Duplicable` calls return `true`. Continuing with the `Kill` challenge, it would not return `true` if the same creature type was picked, but would if they were different, as an example.
Using `DodgeNoot`, this takes the test challenge and returns `true` if it is not a `DodgeNoot`. Using this knowledge, there will never be two `DodgeNoot` goals on the same randomly generated board. You'll have to craft your own logic here but you're a smart cookie, I know you can do it.

### Generate



