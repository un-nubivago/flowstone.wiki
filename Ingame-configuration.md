# Ingame configuration
In the Flowstone's config page there're three subpages: 'cobbleston', 'stone' and 'obsidian'. Each of those handles the respective generation event.

By default, Flowstone can generate vanilla ores only when lava and water would generate stone.

## How it works
By default, in the 'stone' page there is a list of six (6) entries:
+ minecraft:diamon_ore with a value of 1
+ minecraft:gold_ore with a value of 4
+ minecraft:iron_ore with a value of 64
+ minecraft:lapis_ore with a value of 1
+ minecraft:redstone_ore with a value of 16
+ minecraft:stone with a value of 256

This means that, for example, whenever stone would be generated, there is a chance of 4 out of 342 to generate gold ore instead. The number 342 is the sum of each value in this page.

If you want deactivate the generation of one of those six blocks, you have to set its value to 0 or to a negative value.