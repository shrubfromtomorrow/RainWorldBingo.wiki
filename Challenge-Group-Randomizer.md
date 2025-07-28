Challenge Group randomizers take an array of $`n`$ pairs `challenge randomizer/weight` (possibly other groups) identified by their surrounding braces.<br>
They choose one randomizer $`randomizer_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
and return whatever this randomizer returns.<br>
Weights support the decaying weight syntax.<br>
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