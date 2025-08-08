# Randomizer Types
## ChallengeGroup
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
## Range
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
### BombToll
#### Parameters
pass : bool<br>
roomName : string
### Broadcast
#### Parameters
chatLog : string
### CollectPearl
#### Parameters
pearl : string<br>
amount : int<br>
specific : bool
### Craft
#### Parameters
craftee : string<br>
amount : int
### CreatureGate
#### Parameters
amount : int<br>
crit : string
### CycleScore
#### Parameters
target : int
### Damage
#### Parameters
weapon : string<br>
victim : string<br>
amount : int<br>
inOneCycle : bool<br>
region : string
### Depths
#### Parameters
crit : string
### DodgeLeviathan
#### Parameters
none 
### DodgeNoot
#### Parameters
amount : int 
### DontKill
#### Parameters
victim : string
### DontUseItem
#### Parameters
item : string
### Eat
#### Parameters
foodType : string<br>
amountRequired : int
### Echo
#### Parameters
ghost : string<br>
starve : bool<br>
specific : bool<br>
amount : int
### EnterRegion
#### Parameters
region : string
### EnterRegionFrom
#### Parameters
from : string<br>
to : string 
### GlobalScore
#### Parameters
target : int
### GourmandCrush
#### Parameters
amount : int
### GreenNeuron
#### Parameters
moon : bool
### HatchNoodle
#### Parameters
amount : int<br>
atOnce : bool
### Hell
#### Parameters
amount : int
### ItemHoard
#### Parameters
target : string<br>
amount : int<br>
anyShelter : bool<br>
region : string
### Iterator
#### Parameters
moon : bool
### KarmaFlower
#### Parameters
amount : int
### Kill
#### Parameters
crit : string<br>
weapon : string<br>
amount : int<br>
region : string<br>
deathPit : bool<br>
starve : bool<br>
oneCycle : bool
### MaulTypes
#### Parameters
amount : int
### MaulX
#### Parameters
amount : int
### MoonCloak
#### Parameters
deliver : bool
### NeuronDelivery
#### Parameters
neurons : int
### NoNeedleTrading
#### Parameters
none
### NoRegion
#### Parameters
region : string
### PearlDelivery
#### Parameters
region : string
### PearlHoard
#### Parameters
common : bool<br>
region : string<br>
amount : int
### Pin
#### Parameters
target : int<br>
region : string<br>
crit : string
### Popcorn
#### Parameters
amount : int 
### RivCell
#### Parameters
none
### SaintDelivery
#### Parameters
none
### SaintPopcorn
#### Parameters
amount : int
### Steal
#### Parameters
amount : int  
toll : bool  
subject : string
### Tame
#### Parameters
crit : string  
amount : int  
specific : bool
### Trade
#### Parameters
amount : int
### TradeTraded
#### Parameters
amount : int
### Transport
#### Parameters
from : string  
to : string  
crit : string
### Unlock
#### Parameters
unlock : string
### Vista
#### Parameters
room : string