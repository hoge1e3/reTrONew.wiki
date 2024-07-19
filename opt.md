# Optimization Tips
## Use of parameters and local variable
- In default, parameters and local variables in methods are placed in stack and accessed by (IX+d), the slow operation.
- If the method is not called recursively and does not call "waiting" methods like `update`  , place `"static all";` at the top of method block, then these variables are placed in global space, that is faster. 