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

Description: Confirms prevention if at least one of the specified conditions is met.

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


## Items

### Held item
Key word: `item:`

Values:
* item's simple name (e.g `diamond`)
* item's full translation key (e.g. `item.minecraft.diamond`,`block.minecraft.stone`)
* mod's custom [ore dictionary](https://github.com/Redheris/PreventBuild/wiki/Ore-Dictionaries) (e.g `#test`)
* one or more of the above (e.g. `diamond,item.minecraft.diamond,#test`)

Description: Prevents is the held item is equal to one of the specified ones.


## Coordinates

### X coordinate
1. Key word: `x:`

   Values:
   * int (e.g. `13`, `-1002`)
   * inclusive interval (e.g. `-20~50`)
   * one or more of the above (e.g. `14,-30~-5,72`)

   Description: Prevents if the X coordinate of the action matches the specified values.
2. Key word: `x>`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **greater than** the specified value.
3. Key word: `x<`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **less than** the specified value.
4. Key word: `x>=`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the X coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `x<=`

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
2. Key word: `y>`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **greater than** the specified value.
3. Key word: `y<`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **less than** the specified value.
4. Key word: `y>=`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Y coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `y<=`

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
2. Key word: `z>`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **greater than** the specified value.
3. Key word: `z<`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **less than** the specified value.
4. Key word: `z>=`

   Values:
   * int (e.g. `32`)

   Description: Prevents if the Z coordinate of the action is **greater than or equal to** the specified value.
5. Key word: `z<=`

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

2. Key word: `stripWood:`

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

### "Click through" frames or wall signs

This is some kind of "functional" condition that calls another action instead of just preventing the original one. For this reason, it may not work correctly or may cause unexpected behavior when put inside of logical operators with other conditions.

1. Key word: `clickThrough`

   Values:
   * none

   Description:
   * (interactEntity category) Replaces interaction with **item_frame entity** with interaction with the specified
   block it's placed on. **Only if the player isn't sneaking.**
   * (other category) Replaces interaction with **WallSign block** with interaction with the specified
   block it's placed on. **Only if the player isn't sneaking.**

2. Key word: `clickThroughWhen:`

   Values:
   * `sneaking`
   * `standing`
   * `always` (or any another)

   Description:
   * (interactEntity category) Replaces interaction with **item_frame entity** with interaction with the specified
     block it's placed on. **Depends on the player's sneaking status.**
   * (other category) Replaces interaction with **WallSign block** with interaction with the specified
     block it's placed on. **Depends on the player's sneaking status.**