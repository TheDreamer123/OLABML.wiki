# Items are *sdoobid*, blocks. Now.
**Got it...**

**Similar to items, you might want to set a [mod ID](https://github.com/TheDreamer123/OLABML/wiki/Mod-ID#what-about-my-mods-id), as that can save you from forgetting to add the ID.**

**Now that we got that covered, ~~please leave~~ let's get coding a block!**

**Here's the simplest block you can code, your compiled code should look something like this:**

**`BLOCK name="your-block-name"`**

**When creating a block, you have the following parameters available:**

* **`name` - This is the only required parameter. Everything else is optional. It is used to register your block, whatever name you use here, will be your block's registry ID. It's where the [mod ID](https://github.com/TheDreamer123/OLABML/wiki/Mod-ID#what-about-my-mods-id) comes into play. You can either provide the namespace (`brainfuck-mod:blok`) or only provide the name (`blok`). In the first case, it'll use `brainfuck-mod` as the namespace, in the second case, it uses the mod ID you set, crashing the game if it's not found. The game also crashes if this parameter is not found.**
* **`material` - Your block's material. It takes a string that corresponds to the material you pretend to use (`material="sculk"`):**
    * **`air` - For `Material.AIR`;**
    * **`structure_void` - For `Material.STRUCTURE_VOID`;**
    * **`portal` - For `Material.PORTAL`;**
    * **`carpet` - For `Material.CARPET`;**
    * **`plant` - For `Material.PLANT`;**
    * **`underwater_plant` - For `Material.UNDERWATER_PLANT`;**
    * **`replaceable_plant` - For `Material.REPLACEABLE_PLANT`;**
    * **`nether_shoots` - For `Material.NETHER_SHOOTS`;**
    * **`replaceable_underwater_plant` - For `Material.REPLACEABLE_UNDERWATER_PLANT`;**
    * **`water` - For `Material.WATER`;**
    * **`bubble_column` - For `Material.BUBBLE_COLUMN`;**
    * **`lava` - For `Material.LAVA`;**
    * **`snow_layer` - For `Material.SNOW_LAYER`;**
    * **`fire` - For `Material.FIRE`;**
    * **`decoration` - For `Material.DECORATION`;**
    * **`cobweb` - For `Material.COBWEB`;**
    * **`sculk` - For `Material.SCULK`;**
    * **`redstone_lamp` - For `Material.REDSTONE_LAMP`;**
    * **`organic_product` - For `Material.ORGANIC_PRODUCT`;**
    * **`soil` - For `Material.SOIL`;**
    * **`solid_organic` - For `Material.SOLID_ORGANIC`;**
    * **`dense_ice` - For `Material.DENSE_ICE`;**
    * **`aggregate` - For `Material.AGGREGATE`;**
    * **`sponge` - For `Material.SPONGE`;**
    * **`shulker_box` - For `Material.SHULKER_BOX`;**
    * **`wood` - For `Material.WOOD`;**
    * **`nether_wood` - For `Material.NETHER_WOOD`;**
    * **`bamboo_sapling` - For `Material.BAMBOO_SAPLING`;**
    * **`bamboo` - For `Material.BAMBOO`;**
    * **`wool` - For `Material.WOOL`;**
    * **`tnt` - For `Material.TNT`;**
    * **`leaves` - For `Material.LEAVES`;**
    * **`glass` - For `Material.GLASS`;**
    * **`ice` - For `Material.ICE`;**
    * **`cactus` - For `Material.CACTUS`;**
    * **`stone` - For `Material.STONE`;**
    * **`metal` - For `Material.METAL`;**
    * **`snow_block` - For `Material.SNOW_BLOCK`;**
    * **`repair_station` - For `Material.REPAIR_STATION`;**
    * **`barrier` - For `Material.BARRIER`;**
    * **`piston` - For `Material.PISTON`;**
    * **`moss_block` - For `Material.MOSS_BLOCK`;**
    * **`gourd` - For `Material.GOURD`;**
    * **`egg` - For `Material.EGG`;**
    * **`cake` - For `Material.CAKE`;**
    * **`amethyst` - For `Material.AMETHYST`;**
    * **`powder_snow` - For `Material.POWDER_SNOW`;**
    * **`frogspawn` - For `Material.FROGSPAWN`;**
    * **`froglight` - For `Material.FROGLIGHT`;**
    * **`decorated_pot` - For `Material.DECORATED_POT`**
* **`color` - Your block's map color. It takes a string that corresponds to the color you pretend to use (`color="teal"`):**
    * **`clear` - For `MapColor.CLEAR`;**
    * **`pale_green` - For `MapColor.PALE_GREEN`;**
    * **`pale_yellow` - For `MapColor.PALE_YELLOW`;**
    * **`white_gray` - For `MapColor.WHITE_GRAY`;**
    * **`bright_red` - For `MapColor.BRIGHT_RED`;**
    * **`pale_purple` - For `MapColor.PALE_PURPLE`;**
    * **`iron_gray` - For `MapColor.IRON_GRAY`;**
    * **`dark_green` - For `MapColor.DARK_GREEN`;**
    * **`white` - For `MapColor.WHITE`;**
    * **`light_blue_gray` - For `MapColor.LIGHT_BLUE_GRAY`;**
    * **`dirt_brown` - For `MapColor.DIRT_BROWN`;**
    * **`stone_gray` - For `MapColor.STONE_GRAY`;**
    * **`water_blue` - For `MapColor.WATER_BLUE`;**
    * **`oak_tan` - For `MapColor.OAK_TAN`;**
    * **`off_white` - For `MapColor.OFF_WHITE`;**
    * **`orange` - For `MapColor.ORANGE`;**
    * **`magenta` - For `MapColor.MAGENTA`;**
    * **`light_blue` - For `MapColor.LIGHT_BLUE`;**
    * **`yellow` - For `MapColor.YELLOW`;**
    * **`lime` - For `MapColor.LIME`;**
    * **`pink` - For `MapColor.PINK`;**
    * **`gray` - For `MapColor.GRAY`;**
    * **`light_gray` - For `MapColor.LIGHT_GRAY`;**
    * **`cyan` - For `MapColor.CYAN`;**
    * **`purple` - For `MapColor.PURPLE`;**
    * **`blue` - For `MapColor.BLUE`;**
    * **`brown` - For `MapColor.BROWN`;**
    * **`green` - For `MapColor.GREEN`;**
    * **`red` - For `MapColor.RED`;**
    * **`black` - For `MapColor.BLACK`;**
    * **`gold` - For `MapColor.GOLD`;**
    * **`diamond_blue` - For `MapColor.DIAMOND_BLUE`;**
    * **`blue` - For `MapColor.LAPIS_BLUE`;**
    * **`emerald_green` - For `MapColor.EMERALD_GREEN`;**
    * **`spruce_brown` - For `MapColor.SPRUCE_BROWN`;**
    * **`dark_red` - For `MapColor.DARK_RED`;**
    * **`terracotta_white` - For `MapColor.TERRACOTTA_WHITE`;**
    * **`terracotta_orange` - For `MapColor.TERRACOTTA_ORANGE`;**
    * **`terracotta_magenta` - For `MapColor.TERRACOTTA_MAGENTA`;**
    * **`terracotta_light_blue` - For `MapColor.TERRACOTTA_LIGHT_BLUE`;**
    * **`terracotta_yellow` - For `MapColor.TERRACOTTA_YELLOW`;**
    * **`terracotta_lime` - For `MapColor.TERRACOTTA_LIME`;**
    * **`terracotta_pink` - For `MapColor.TERRACOTTA_PINK`;**
    * **`terracotta_gray` - For `MapColor.TERRACOTTA_GRAY`;**
    * **`terracotta_light_gray` - For `MapColor.TERRACOTTA_LIGHT_GRAY`;**
    * **`terracotta_cyan` - For `MapColor.TERRACOTTA_CYAN`;**
    * **`terracotta_purple` - For `MapColor.TERRACOTTA_PURPLE`;**
    * **`terracotta_blue` - For `MapColor.TERRACOTTA_BLUE`;**
    * **`terracotta_brown` - For `MapColor.TERRACOTTA_BROWN`;**
    * **`terracotta_green` - For `MapColor.TERRACOTTA_GREEN`;**
    * **`terracotta_red` - For `MapColor.TERRACOTTA_RED`;**
    * **`terracotta_black` - For `MapColor.TERRACOTTA_BLACK`;**
    * **`dull_red` - For `MapColor.DULL_RED`;**
    * **`dull_pink` - For `MapColor.DULL_PINK`;**
    * **`dull_crimson` - For `MapColor.DULL_CRIMSON`;**
    * **`teal` - For `MapColor.TEAL`;**
    * **`dark_aqua` - For `MapColor.DARK_AQUA`;**
    * **`dark_dull_pink` - For `MapColor.DARK_DULL_PINK`;**
    * **`bright_teal` - For `MapColor.BRIGHT_TEAL`;**
    * **`deepslate_gray` - For `MapColor.DEEPSLATE_GRAY`;**
    * **`raw_iron_pink` - For `MapColor.RAW_IRON_PINK`;**
    * **`lichen_green` - For `MapColor.LICHEN_GREEN`**

# Blocks with no items?
**Block items... Right...**

**Well, if you want to create an item for your block, you can use the command `BLOCK-ITEM`, it takes all the exact same arguments as [regular items](https://github.com/TheDreamer123/OLABML/wiki/Items) and one additional argument, `block`.**

**The `block` parameter takes the identifier of the block this item corresponds to, it can be modded (`block="hi:there"`) or not (`block="minecraft:fire"`), in the case of vanilla items, the namespace can be omitted (`block="soul_fire"`).**

# Where example?
**Right here. You get 2 this time.**

**The first example will be for a block, let's say it is named `brainfuck-mod:test_blok`, has a sculk material and plays the netherite block sound.**

**Your code should look something like:**
```brainfuck
++++[++++>---<]>-.++++++++++.+++.[----->+<]>.++++++++.---[->++++<]>.+[----->+<]>+
.-------------.++++++++++++.--------.-[++++>-----<]>.+[-->+<]>+++.-[->+++<]>-
.[--->+<]>----.+++[->+++<]>++.++++++++.+++++.--------.-[--->+<]>--.+[->+++<]>+
.++++++++.+++[----->++<]>+.-[-->+++++<]>-.++.-----------.[----->+++<]>--.[->++<]>
.+++[->+++<]>.[--->+<]>----.+.+[->+++<]>.+++.++++++++++.+++.----.+[++>---<]>.--
.+[----->+<]>.------------.--[--->+<]>-.+++[->+++<]>.+++++++++++++.---------.--------
.+++++++++++.--[->+++<]>-.+[-->+<]>+++.[----->++<]>-.+++[->+++<]>+.-[--->+<]>-
.---------.-.+[++>---<]>.--.---[->++++<]>-.----.++++++.-------.----------.-[----->+<]>
.+++[->+++++<]>.---.++++++.-----.[-->+<]>+++++.+[-->+<]>+++.[--->++<]>++.---------
.[--->+<]>---.------------.---.+++++++++++++.---------.+++++++++++.+++[->+++<]>
.+[--->+<]>.[----->+<]>+.
```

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