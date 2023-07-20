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
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**
    * **`` - For `MapColor.`;**

# Blocks with no items?
**Block items... Right...**

**Well, if you want to create an item for your block, you can use the command `BLOCK-ITEM`, it takes all the exact same arguments as [regular items](https://github.com/TheDreamer123/OLABML/wiki/Items) and one additional argument, `block`.**

**The `block` parameter takes the identifier of the block this item corresponds to, it can be modded (`block="hi:there"`) or not (`block="minecraft:fire"`), in the case of vanilla items, the namespace can be omitted (`block="soul_fire"`).**

# Where example?
**Right here. You get 2 this time.**