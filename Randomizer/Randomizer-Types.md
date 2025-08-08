# Randomizer Types
## Boolean
Bool randomizers take one parameter $`p`$ such that $`0.0 \leq p \leq 1.0`$.  
They return `true` with a probability $`p`$ or `false` with a probability $`1-p`$.  
The leading 0 is required for probabilities $`p < 1`$. Otherwise, it will default to a probability $`p=0`$.
### Syntax
General:
```
{Bool:<OptionalName> <p>}
```
Example:
```
{Bool:myName 0.1}
```
## Integer
Range randomizers take two integer parameters $`min, max`$. They do not require $`min \leq max`$, but it is encouraged to follow this practice. For the rest of this article, we will assume this inequality is true.  
They return a random integer $`n`$ such that $`min \leq n \leq max`$ following a uniform distribution.  
### Syntax
General:
```
{Range:<OptionalName> <min>, <max>
```
Example:
```
{Range:Nice 6,9}
```
## String
String randomizers take an array of $`n`$ parameters `<string>:<weight>` delimited by square brackets and separated by commas.  
They return one of the strings $`string_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
Weights support the decaying weight syntax.
### Syntax
General:
```
{String:<OptionalName> [<string1>:<weight1>, ...]}
```
Example:
```
{String:Weapons [Spear:3, LillyPuck:[2, 0], ScavengerBomb:[2, 1, 0]]}
```
## Generic challenge
Challenge Group randomizers take an array of $`n`$ pairs `challenge randomizer/weight` (possibly other groups) identified by their surrounding braces.  
They choose one randomizer $`randomizer_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
and return whatever this randomizer returns.  
Weights support the decaying weight syntax.
### Syntax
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
## Specific challenges:
### Achievement
#### Parameters
passage : string
### AllRegionsExcept
#### Parameters
region : string<br>
required : int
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