String randomizers take an array of $`n`$ parameters `<string>:<weight>` delimited by square brackets and separated by commas.<br>
They return one of the strings $`string_k`$ with a probability $`p`$ such that
```math
p = {weight_k \over \sum_{i=1}^n weight_i}
```
Weights support the decaying weight syntax.<br>
### Syntax
General:
```
{String:<OptionalName> [<string1>:<weight1>, ...]}
```
Example:
```
{String:Weapons [Spear:3, LillyPuck:[2, 0], ScavengerBomb:[2, 1, 0]]}
```