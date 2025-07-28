Range randomizers take two integer parameters $`min, max`$. They do not require $`min \leq max`$, but it is encouraged to follow this practice. For the rest of this article, we will assume this inequality is true.<br>
They return a random integer $`n`$ such that $`min \leq n \leq max`$ following a uniform distribution.<br>
### Syntax
General:
```
{Range:<OptionalName> <min>, <max>
```
Example:
```
{Range:Nice 6,9}
```