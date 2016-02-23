# Getting started
Launch **BoolShell.java**.

![User Interface]( http://i.imgur.com/hXCw9sa.jpg)

# Datatypes
* Value - _true _or _false_
* Variable - _v1_, _v2_ and so on
* Reference - _#0_, _#1_ and so on

# Commands
* **not** arg1 - Creates the logical formula _not(arg1)_
  * arg1 is a Value, Variable or Reference
* **and** arg1 arg2 - Creates the logical formula _(arg1 and arg2)_
  * arg1 is a Value, Variable or Reference
  * arg2 is a Value, Variable or Reference
* **or** arg1 arg2 - Creates the logical formula _(arg1 or arg2)_
  * arg1 is a Value, Variable or Reference
  * arg2 is a Value, Variable or Reference
* **show** arg1 - Shows the given reference in the console
  * arg1 is a Reference
* **list** - Lists all saved references in the console
* **simplify** arg1 - Simplifies a given logical formula, e.g. _(true and v2)_ gets simplified to _true_
  * arg1 is a Reference
* **subst** arg1 arg2 arg3 - Substitues a variable in a reference by a given value, variable or reference
  * arg1 is a Reference
  * arg2 a Variable
  * arg3 a Value, Variable or Reference
* **quit** - Terminates the program