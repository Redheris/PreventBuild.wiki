## Basic logical operators

Logical operators are the only ones that take values from the following lines.

### And
Key word: `and:`

Values:
* one or more other conditions or operators in the next lines.

Description: Confirms prevention if every of the specified conditions is met.

### Or
Key word: `or:`

Values:
* one or more other  conditions or operators in the next lines.

Description: Confirms prevention if at least one of the specified conditions is met.

### Not
Key word: `not:`

Values:
* condition or operator in the next line.

Description: Confirms prevention if the specified condition wasn't met.

### NullCondition
Key word: -

Values:
* none

Description: Doing nothing, prevents nothing. And there is no way to use it in configs.
Just letting you know that this technical thing exists.


## Blocks

### Block equals
Key word: `block:`

Values:
* block's simple name (e.g. `stone`)
* block's full translation key (e.g. `block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents if the current block or held block is equal to one of the specified ones.

### Block above
Key word: `blockAbove:`

Values:
* block's simple name (e.g. `stone`)
* block's full translation key (e.g. `block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents if the block above the current one or placement position is equal to one of the specified ones.

### Block below
Key word: `blockBelow:`

Values:
* block's simple name (e.g. `stone`)
* block's full translation key (e.g. `block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents if the block below the current one or placement position is equal to one of the specified ones.

### Block is adjacent to
Key word: `blockAdj:`

Values:
* block's simple name (e.g. `stone`)
* block's full translation key (e.g. `block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents if the current block or placement position is adjacent to one of the specified ones.

### Looking at
Key word: `lookingAt:`

Values:
* block's simple name (e.g. `stone`)
* block's full translation key (e.g. `block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents if the block the player is looking at is equal to one of the specified ones.

### Replace block
1. Key word: `replaceBlock`

   Values: none

   Description: Prevents the replacement of any blocks other than air.

2. Key word: `replaceBlock:`

   Values:
	* block's simple name (e.g. `stone`)
	* block's full translation key (e.g. `block.minecraft.stone`)
	* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
	* one or more of the above (e.g. `stone,block.minecraft.grass_block,#test`)

Description: Prevents the replacement of any **specified** blocks other than air.

### Block state
Key word: `state:`

Values:
* case insensitive string value of type `key=value` (e.g. `waterlogged=true`)

Description: Prevents if the block has the specified state with the specified value.


## Items

### Held item
Key word: `item:`

Values:
* item's simple name (e.g `diamond`)
* item's full translation key (e.g. `item.minecraft.diamond`,`block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g `#test`)
* one or more of the above (e.g. `diamond,item.minecraft.diamond,#test`)

Description: Prevents if the held item is equal to one of the specified ones.

### Item's enchantment
Key word: `enchant:`

Values:
* enchantment's simple name (e.g. `efficiency`)
* enchantment's name with its namespace (e.g. `minecraft:efficiency`)
* enchantment (in both variant above) with a specified level (e.g. `minecraft:efficiency^5`)

Description: Prevents if the held item has the specified enchantment. If the enchantment's level isn't specified,
then only the presence of the enchantment will be checked.

### Item's custom name
Key word: `customName:`

Values:
* String value of the item's **custom** name (e.g. `Excalibur`)

Description: Prevents if the held item has the specified custom name. Will be passed if the item has no custom name.

### Item's remaining durability
1. Key word: `durability:`

   Values:
   * int value of the remaining durability (e.g. `0`, `100`)

   Description: Prevents if the held item has a remaining durability
   **equal to** the specified value.
2. Key word: `durability<:`

   Values:
   * int value of the remaining durability (e.g. `0`, `100`)

   Description: Prevents if the held item has a remaining durability
   **less than** the specified value.
3. Key word: `durability>:`

   Values:
   * int value of the remaining durability (e.g. `0`, `100`)

   Description: Prevents if the held item has a remaining durability
   **greater than** the specified value.
4. Key word: `durability<=:`

   Values:
   * int value of the remaining durability (e.g. `0`, `100`)

   Description: Prevents if the held item has a remaining durability
   **less than or equal to** the specified value.
5. Key word: `durability>=:`

   Values:
   * int value of the remaining durability (e.g. `0`, `100`)

   Description: Prevents if the held item has a remaining durability
   **greater than or equal to** the specified value.

### Item's damage (lost durability)
1. Key word: `damage:`

   Values:
   * int value of the damage (e.g. `0`, `100`)

   Description: Prevents if the held item has a damage (lost durability)
   **equal to** the specified value.
2. Key word: `damage<:`

   Values:
   * int value of the damage (e.g. `0`, `100`)

   Description: Prevents if the held item has a damage (lost durability)
   **less than** the specified value.
3. Key word: `damage>:`

   Values:
   * int value of the damage (e.g. `0`, `100`)

   Description: Prevents if the held item has a damage (lost durability)
   **greater than** the specified value.
4. Key word: `damage<=:`

   Values:
   * int value of the damage (e.g. `0`, `100`)

   Description: Prevents if the held item has a damage (lost durability)
   **less than or equal to** the specified value.
5. Key word: `damage>=:`

   Values:
   * int value of the damage (e.g. `0`, `100`)

   Description: Prevents if the held item has a damage (lost durability)
   **greater than or equal to** the specified value.


## Coordinates

### X coordinate
1. Key word: `x:`

   Values:
	* int (e.g. `13`, `-1002`)
	* inclusive interval (e.g. `-20~50`)
	* one or more of the above (e.g. `14,-30~-5,72`)

   Description: Prevents if the X coordinate of the action matches the specified values.
2. Key word: `x>:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **greater than** the specified value.
3. Key word: `x<:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **less than** the specified value.
4. Key word: `x>=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `x<=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **less than or equal to** the specified value.

### Y coordinate
1. Key word: `y:`

   Values:
	* int (e.g. `13`, `-1002`)
	* inclusive interval (e.g. `-20~50`)
	* one or more of the above (e.g. `14,-30~-5,72`)

   Description: Prevents if the Y coordinate of the action matches the specified values.
2. Key word: `y>:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **greater than** the specified value.
3. Key word: `y<:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **less than** the specified value.
4. Key word: `y>=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `y<=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **less than or equal to** the specified value.

### Z coordinate
1. Key word: `z:`

   Values:
	* int (e.g. `13`, `-1002`)
	* inclusive interval (e.g. `-20~50`)
	* one or more of the above (e.g. `14,-30~-5,72`)

   Description: Prevents if the Z coordinate of the action matches the specified values.
2. Key word: `z>:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **greater than** the specified value.
3. Key word: `z<:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **less than** the specified value.
4. Key word: `z>=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `z<=:`

   Values:
	* int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **less than or equal to** the specified value.


## Entities

### Entity equals
Key word: `entity:`

Values:
* entities's simple name (e.g. `horse`)
* entity's full translation key (e.g. `entity.minecraft.horse`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g. `#test`)
* one or more of the above (e.g. `horse,entity.minecraft.item_frame,#test`)

Description: Prevents if the entity is equal to one of the specified ones.


## Advanced (Other)

### Stripping logs and wood
1. Key word: `stripWood`

   Values:
	* none

   Description: Prevents stripping **any** of logs/wood/stems/hyphae.

2. Key word: `stripWoodExcept:`

   Values:
	* block's simple name (e.g. `oak_wood`)
	* block's full translation key (e.g. `block.minecraft.oak_wood`)
	* one or more of the above (e.g. `block.minecraft.oak_wood,crimson_stem`)

   Description: Prevents stripping of logs/wood/stems/hyphae **except those specified**.

### Carpet on carpet
Key word: `carpetOnCarpet`

Values:
* none

Description: Prevents placing carpet-type blocks on top of another carpet-like block.

### Dimension
Key word: `dimension:`

Values:
* dimension's simple name:
	* `the_nether`
	* `the_end`
	* `overworld`
* dimension entry's full string id (e.g. `minecraft:the_end`)

Description: Prevents if the player in the specified dimension.

### Double slab
Key word: `doubleSlab`

Values:
* none

Description: Prevents building a double slab blocks. Also prevents breaking such blocks
if placed in the "break" or "other" category.

### Hand type
Key word: `hand:`

Values:
* `main_hand`
* `off_hand` (or any another)

Description: Prevent if an action is performed with the specified hand.

### 
Key word: `isSneaking:`

Values:
* `true`
* `false`

Description: Prevents depending on whether the player is sneaking or standing.