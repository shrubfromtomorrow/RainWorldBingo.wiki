# Randomizer Profiles
Randomizer profiles are files containing all the information needed for the mod to generate random goals. They obey a somewhat lax syntax but should allow you to make somewhat advanced generation rules.


## How it works
A profile is one root-level [ChallengeGroup](./Challenge-Group-Randomizer) randomizer, and however many pairs of subrandomizer/weight you like within that. These subrandomizers can be [specific challenge randomizers](#specific-challenge) or other groups, and you can nest them practically as much as you like.

### General Syntax
The syntax for a randomizer is `{<Type> : <OptionalName> <Content>}` where content is specific to each randomizer.  
The syntax for a simple weight is just that weight as an integer. For decaying weights (weights that change whenever the associated item is randomly selected), the syntax is `[<weight1>, <weight2>, ...]`. The brackets are optional, but recommended for clarity.  
For specific challenge randomizers, `<Content>` is a list of `<variable_name>-<Randomizer>` where `<Randomizer>` has to be of appropriate type for the associated variable.  
For example, here is a simple unnamed weighted randomizer that will generate a GreenNeuronChallenge a maximum of one time and with a 60% probability to require delivering to moon :
```
{GreenNeuron:
	moon-{Bool: 0.60}
}[1, 0]
```

### Named Randomizers
Randomizer names can be used to avoid repeating recurring randomizers. Randomizers are classified in 4 categories by their names.  
- The first category and simplest to understand is `Unnamed`. Such randomizer are created by leaving their `<OptionalName>` empty, it requires its `<Content>` to be filled and cannot be reused.
- The second category is `New Name`. Created by giving it an `<OptionalName>` that has not been used earlier in the file, it requires its `<Content>` to be filled and can be reused by the last two categories.
- The third category is `Copy`. Created by giving it an `<OptionalName>` that already exists. Its `<Content>` will be ignored and instead copied from the first randomizer with that name, creating a new independent copy.
- The fourth and final category is `Reference`. Created by giving it an `<OptionalName>` that already exists, preceded by a `~`. Its `<Content>`will be ignored because no new randomizer is created, it instead points to the first randomizer with that name, and as such they share weights decay.

### General string rules
When referring to :
- an item or a creature, use their internal name as displayed on the official wiki.  
- a region, use their two-letter acronym, all uppercase.  
- a passage, use their standard name, capitalized and without `The`.  
- a safari unlock, use the two-letter acronym of the region followed by `-safari`.  
- a slugcat unlock, use their full name, capitalized.


## List of all randomizer types:
### Boolean
Bool randomizers take one parameter $`p`$ such that $`0.0 \leq p \leq 1.0`$.  
They return `true` with a probability $`p`$ or `false` with a probability $`1-p`$.  
The leading 0 is required for probabilities $`p < 1`$. Otherwise, it will default to a probability $`p=0`$.
#### Syntax
General:
```
{Bool:<OptionalName> <p>}
```
Example:
```
{Bool:myName 0.1}
```
### Integer
Range randomizers take two integer parameters $`min, max`$. They do not require $`min \leq max`$, but it is encouraged to follow this practice. For the rest of this article, we will assume this inequality is true.  
They return a random integer $`n`$ such that $`min \leq n \leq max`$ following a uniform distribution.  
#### Syntax
General:
```
{Range:<OptionalName> <min>, <max>
```
Example:
```
{Range:Nice 6,9}
```
### String
String randomizers take an array of $`n`$ parameters `<string>:<weight>` delimited by square brackets and separated by commas.  
They return one of the strings $`string_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
Weights support the decaying weight syntax.
#### Syntax
General:
```
{String:<OptionalName> [<string1>:<weight1>, ...]}
```
Example:
```
{String:Weapons [Spear:3, LillyPuck:[2, 0], ScavengerBomb:[2, 1, 0]]}
```
### Generic challenge
Challenge Group randomizers take an array of $`n`$ pairs `challenge randomizer/weight` (possibly other groups) identified by their surrounding braces.  
They choose one randomizer $`randomizer_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
and return whatever this randomizer returns.  
Weights support the decaying weight syntax.
#### Syntax
General:
```
{ChallengeGroup:<OptionalName> {Randomizer1}<weight1>{Randomizer2}<weight2>...}
```
Example:
```
{ChallengeGroup:myName
	{DodgeLeviathan:
	}[1,0]
	{GreenNeuron:
		moon-{Bool: 0.1}
	}1
}
```
### Specific challenge
[Achievement](./Achievement-Randomizer)  
[AllRegionsExcept](./AllRegionsExcept-Randomizer)  
[BombToll](./BombToll-Randomizer)  
[Broadcast](./Broadcast-Randomizer)  
[CollectPearl](./CollectPearl-Randomizer)  
[Craft](./Craft-Randomizer)  
[CreatureGate](./CreatureGate-Randomizer)  
[CycleScore](./CycleScore-Randomizer)  
[Damage](./Damage-Randomizer)  
[Depths](./Depths-Randomizer)  
[DodgeLeviathan](./DodgeLeviathan-Randomizer)  
[DodgeNoot](./DodgeNoot-Randomizer)  
[DontKill](./DontKill-Randomizer)  
[DontUseItem](./DontUseItem-Randomizer)  
[Eat](./Eat-Randomizer)  
[Echo](./Echo-Randomizer)  
[EnterRegion](./EnterRegion-Randomizer)  
[EnterRegionFrom](./EnterRegionFrom-Randomizer)  
[GlobalScore](./GlobalScore-Randomizer)  
[GourmandCrush](./GourmandCrush-Randomizer)  
[GreenNeuron](./GreenNeuron-Randomizer)  
[HatchNoodle](./HatchNoodle-Randomizer)  
[Hell](./Hell-Randomizer)  
[ItemHoard](./ItemHoard-Randomizer)  
[Iterator](./Iterator-Randomizer)  
[KarmaFlower](./KarmaFlower-Randomizer)  
[Kill](./Kill-Randomizer)  
[MaulTypes](./MaulTypes-Randomizer)  
[MaulX](./MaulX-Randomizer)  
[MoonCloak](./MoonCloak-Randomizer)  
[NeuronDelivery](./NeuronDelivery-Randomizer)  
[NoNeedleTrading](./NoNeedleTrading-Randomizer)  
[NoRegion](./NoRegion-Randomizer)  
[PearlDelivery](./PearlDelivery-Randomizer)  
[PearlHoard](./PearlHoard-Randomizer)  
[Pin](./Pin-Randomizer)  
[Popcorn](./Popcorn-Randomizer)  
[RivCell](./RivCell-Randomizer)  
[SaintDelivery](./SaintDelivery-Randomizer)  
[SaintPopcorn](./SaintPopcorn-Randomizer)  
[Steal](./Steal-Randomizer)  
[Tame](./Tame-Randomizer)  
[Trade](./Trade-Randomizer)  
[TradeTraded](./TradeTraded-Randomizer)  
[Transport](./Transport-Randomizer)  
[Unlock](./Unlock-Randomizer)  
[Vista](./Vista-Randomizer)  