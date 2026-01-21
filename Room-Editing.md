Advanced Geomancy, a commonly used tool for making custom room files, does not yet natively support modded enemies. This may be discouraging to some, but it was accounted for when developing MyriadLoader. 

There is a workaround that allows you to add modded enemies and objects to your rooms using Advanced Geomancy and some mild text editing.

If you want to add a custom enemy to your .roo file, take the following steps:

**1. Design your room like normal, but use a placeholder object (such as ghosts, swarmers, etc.) in place of each modded type you want to include.**

**2. Export your room like normal, making note of where your placeholder objects are.**

**3. Go into the exported .roo file, and replace all numeric IDs for your placeholders with the ID MyriadLoader created for your custom enemy.**