# File configuration
The ingame configuration allow you to change the frequencies with blocks are generate, but editing the .minecraft/config/flowstone.cfg you can add each block you want.
## How it works
This is the default flowstone.cfg

    # Configuration file

    general {

        cobblestone {
            I:"minecraft:cobblestone"=1
        }

        stone {
            I:"minecraft:diamond_ore"=1
            I:"minecraft:gold_ore"=4
            I:"minecraft:iron_ore"=64
            I:"minecraft:lapis_ore"=1
            I:"minecraft:redstone_ore"=16
            I:"minecraft:stone"=256
        }

        obsidian {
            I:"minecraft:obsidian"=1
        }

    }

If you want, for example, to have a 50% chance to generate quatz ore instead of obsidian, you have to add `I:"minecrfat:quartz_ore"=1` under `I:"minecraft:obsidian"=1`.