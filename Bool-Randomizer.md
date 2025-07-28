Bool randomizers take one parameter $`p`$ such that $`0.0 \leq p \leq 1.0`$.<br>
They return `true` with a probability $`p`$ or `false` with a probability $`1-p`$.<br>
The leading 0 is required for probabilities $`p < 1`$. Otherwise, it will default to a probability $`p=0`$.<br>
### Syntax
General:
```
{Bool:<OptionalName> <p>}
```
Example:
```
{Bool:myName 0.1}
```