# Ingame configuration
In the Flowstone's config page there're three subpages: 'cobbleston', 'stone' and 'obsidian'. Each of those handles the respective generation event.

By default, Flowstone has a chance to generate vanilla ores only when lava and water would generate stone.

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

I know, coal ore is missing, I choose to not insert it in the default config because 1) coal, in real life, doesn't comes from lava, it comes from fossils and 2) in vanilla minecraft you can produce a lot of charcoal (that is basically the same) with trees. Of course you can add it whenever you want!