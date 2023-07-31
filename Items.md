# Logging is lame, how about the real stuff? Items, perhaps?
**Alright, alright, I hear you, jeez...**

**⚠ WARNING ⚠ From this point on, the line between average Java "Hello World!" program size code and Gott Ist Tot size code begins to fade away, and quickly, very very very very very quickly. Be ready for what's possibly one of the worst monsters you'll code in your entire life...**

**After this point, I highly recommend dividing it by parts and constantly clearing the array using the `c` command. If you don't know about it, it's a custom command for my library, you can read about it [here](https://github.com/TheDreamer123/OLABML/wiki#so-you-decided-to-mod-mincraft-with-brainfuck-very-well-then)!**

**With that said... ~~Please no~~...**

**Before starting, you might want to set a [mod ID](https://github.com/TheDreamer123/OLABML/wiki/Mod-ID#what-about-my-mods-id) first, this might save you if you forget to put the ID where it belongs.**

**Done? Good to know (why are you still doing this?)!**

**Let's create your first item! Your compiled code should look something like this:**

**`ITEM name="your-item-name";`**

**When creating an item, you have the following parameters available:**

* **`name` - This is the only required parameter. Everything else is optional. It is used to register your item, whatever name you use here, will be your item's registry ID. It's where the [mod ID](https://github.com/TheDreamer123/OLABML/wiki/Mod-ID#what-about-my-mods-id) comes into play. You can either provide the namespace (`brainfuck-mod:cool-item`) or only provide the name (`cool-item`). In the first case, it'll use `brainfuck-mod` as the namespace, in the second case, it uses the mod ID you set, crashing the game if it's not found. The game also crashes if this parameter is not found.**
* **`fireproof` - This parameter takes a boolean, by setting the boolean to `true`, it makes your item fireproof (`fireproof="true"`);**
* **`food` - This parameter takes a boolean, by setting the boolean to `true`, it makes your item a food item (`food="true"`). Food is quite a complex task so, for the sake of your sanity (please tell me you're sane and that you're stopping here...), I made it a [different topic](#);**
* **`maxCount` - This parameter defines the maximum stack size for your item (`maxCount=4`);**
* **`rarity` - Your item's rarity. It takes a string that corresponds to the rarity you pretend to use (`rarity="uncommon"`):**
    * **`common` - If your item is to be considered `common` (majority of items). It is also the default value;**
    * **`uncommon` - If your item is to be considered `uncommon` (totem of undying);**
    * **`rare` - If your item is to be considered `rare` (music discs);**
    * **`epic` - If your item is to be considered `epic` (enchanted golden apple).**
* **`remainder` - Used if you want your item to leave something when used in a crafting table (milk bucket after being used to ~~bake~~ manufacture a cake), the resulting item can either be modded (`remainder="cool-mod-someone-else-made:i-am-also-cool"`) or not (`remainder="minecraft:obsidian"`). In the case of vanilla items, the namespace can be omitted (`remainder="dirt"`);**
* **`groups` - This parameter is used to define which item groups will your custom item appear on (only vanilla groups, sadly), you use a comma to separate each group (`groups="building_blocks,colored_blocks"`). Just to let you know, the same group is allowed more than once, do with this information what you will. The possible options are:**
    * **`building_blocks` - To add your item to the `Building Blocks` group;**
    * **`colored_blocks` - To add your item to the `Colored Blocks` group;**
    * **`natural` - To add your item to the `Natural Blocks` group;**
    * **`functional` - To add your item to the `Functional Blocks` group;**
    * **`redstone` - To add your item to the `Redstone Blocks` group;**
    * **`tools` - To add your item to the `Tools & Utilities` group;**
    * **`combat` - To add your item to the `Combad` group;**
    * **`food_and_drink` - To add your item to the `Food & Drinks` group;**
    * **`ingredients` - To add your item to the `Ingredients` group;**
    * **`spawn_eggs` - To add your item to the `Spawn Eggs` group;**
    * **`operator` - To add your item to the `Operator Utilities` group.**

# I am hungy, how do I make my item make me not hungy?
**Food, huh... Alright.**

**If you wish to make your item a more complex food item, you can use these parameters:**
* **`drink` - This parameter takes a boolean, if the boolean value is `true` (`drink="true"` ), then it'll be considered a drink (potions);**
* **`result` - Used if you want your item to leave something when consumed (mushroom stew), the resulting item can either be modded (`result="foo-bottles:bar-bottle"`) or not (`result="minecraft:glass_bottle"`). In the case of vanilla items, the namespace can be omitted (`result="bowl"`);**
* **`noBurp` - This parameter takes a boolean, if the boolean value is `true` (`noBurp="true"` ), the burp sound after consumption will not play;**
* **`alwaysEdible` - This parameter takes a boolean, if the boolean value is `true` (`alwaysEdible="true"`), the item can always be consumed;**
* **`hunger` - This parameter takes an integer (`hunger=2`), whatever value it is, it's the amount of hunger it restores when consumed;**
* **`meat` - This parameter takes a boolean, if the boolean value is `true` (`meat="true"`), it can be eaten by wolves;**
* **`saturation` - This parameter takes a float (`saturation=0.2`), whatever value it is, it's the amount of saturation it restores when consumed;**
* **`snack` - This parameter takes a boolean, if the boolean value is `true` (`snack="true"`), the item will be consumed in half the expected time;**
* **`effectX` - The most complex of 'em all... In order to add effects, you'll write effect0, effect1, effect2... The last effect applied is the last consecutive, so, if you have effect0, effect2, only effect0 will be applied. An effect can take the following parameters:**

    **BEFORE ANYTHING!!! As these are parameters inside a parameter, any time you have to use a quote, you should use \\", otherwise the library will mess up.**
    * **`id` - The effect's ID, can be a modded effect (`effectX="id=\"statuz-effectz:hey-there-hello\""`) or not (`effectX="id=\"minecraft:regeneration\""`). In the case of vanilla effects, the namespace can be omitted (`effectX="id=\"absorption\""`);**
    * **`duration` - The amount of time in ticks the effect will last (`effectX="duration=1200"`), if not provided, the effect will last for 600 ticks or 30 seconds;**
    * **`amplifier` - The strength of the effect (`effectX="amplifier=3"`), if not provided, the effect will have an amplifier of 0;**
    * **`ambient` - This parameter takes a boolean, if the boolean value is `true` (`effectX="ambient=\"true\""`), the particles will be transparent;**
    * **`showParticles` - This parameter takes a boolean, if the boolean value is `true` (`effectX="showParticles=\"true\""`), the particles will be visible;**
    * **`showIcon` - This parameter takes a boolean, if the boolean value is `true` (`effectX="showIcon=\"true\""`), the effect's icon will appear in-game;**
    * **`chance` - This parameter dictates the chance of a player having this effect (`effectX="chance=0.5"`), goes from 0.0 to 1.0, takes a float.**

# For the love of God... I need an example.
**Yeah, yeah, you shouldn't be using this in the first place.**

**But whatever, let's say you want an item named `brainfuck-mod:test` that stacks up to 4, regenerates 4 hunger points, 0.3 saturation points and has a 30% chance of giving speed 3 for 1 minute when consumed.**

**Your code should look something like:**
```brainfuck
-[------->+<]>.+++++++++++.[----->+<]>+.++++++++.-----[->++++<]>.+[----->+<]>+
.-------------.++++++++++++.--------.-[++++>-----<]>.+[-->+<]>+++.-[->+++<]>-
.[--->+<]>----.+++[->+++<]>++.++++++++.+++++.--------.-[--->+<]>--.+[->+++<]>+
.++++++++.+++[----->++<]>+.-[-->+++++<]>-.++.-----------.[----->+++<]>--.[->++<]>
.+++[->+++<]>.[--->+<]>----.+.[-->+++++<]>.--.+[----->+<]>.------------.+[--->+<]>++
.[-->+<]>+++++++.+[--->+<]>+++.++++++.-------.++++++.[-->+<]>+++.---------
.-[--->++<]>--.++[->+++<]>.+++++++++..-----------.[++++>-----<]>.+[-->+<]>+++
.[----->++<]>.--.+++.++[->+++<]>.+[--->+<]>.--.-[--->++<]>--.[--->+<]>---.-------
.-------.--.+++++++++++++.[-->+<]>++++.---------.-[--->++<]>--.---[->++++<]>-
.++[->+++<]>++.--[--->+<]>-.+.---.+++[->+++<]>++.--[--->+<]>-.-----------.++++++
.-.[------>+<]>.[->+++++<]>-.--.+++++.[--->++<]>--.+[->+++<]>++.+..-.--.-[--->+<]>--
.[++>---<]>++.+[----->+<]>.+[-->+<]>+++.+[->+++<]>.-----.[++++>-----<]>.+[-->+++<]>-
.-[->++++++<]>.[----->++<]>-.---.-----------..-.--------.-[->++++++<]>.--.+[->+++<]>+
.--[--->+<]>-.---.+++[->+++<]>++.--[--->+<]>-.-----------.++++++.-.[------>+<]>
.[->+++++<]>.+.--..[--->++<]>.[->+++<]>+.++++++++++++.+++.----.---.---.+++.----
.+++++++++++++.[-->+<]>++++.-----------.--[--->++<]>.+[->+++<]>.+++++.-------
.+++++++++++++.-----------.++.-[++++>-----<]>.[->+++++<]>-.--.+++++.[--->++<]>
.[----->+<]>+.
```

**Which when compiled, would translate to something like:**

`BLOCK name="brainfuck-mod:test_blok" material="sculk" soundGroup="netherite";`

**Tada! You have a block now!**

**Let's make a block item for this new block now.**

**Your code should look something like:**
```brainfuck
++++[++++>---<]>-.++++++++++.+++.[----->+<]>.++++++++.[->++++<]>+.+++[-->+++<]>+
.+++++++++++.[----->+<]>+.++++++++.-----[->++++<]>.[->+++<]>++.++++++++++.+++
.------------.++++++++.-[->+++<]>-.+[-->+<]>+++.-[->+++<]>-.[--->+<]>----
.+++[->+++<]>++.++++++++.+++++.--------.-[--->+<]>--.+[->+++<]>+.++++++++
.+++[----->++<]>+.-[-->+++++<]>-.++.-----------.[----->+++<]>--.[->++<]>
.+++[->+++<]>.[--->+<]>----.+.+[->+++<]>.+++.++++++++++.+++.----.+[++>---<]>
.--.+[----->+<]>+.-------------.++++++++++++.--------.-[++++>-----<]>.+[-->+<]>+++
.-[->+++<]>-.[--->+<]>----.+++[->+++<]>++.++++++++.+++++.--------.-[--->+<]>--
.+[->+++<]>+.++++++++.+++[----->++<]>+.-[-->+++++<]>-.++.-----------.[----->+++<]>--
.[->++<]>.+++[->+++<]>.[--->+<]>----.+.+[->+++<]>.+++.++++++++++.+++.----.+[++>---<]>
.[----->+<]>+.
```

**Which when compiled, would translate to something like:**

`BLOCK-ITEM block="brainfuck-mod:test_blok" name="brainfuck-mod:test_blok";`