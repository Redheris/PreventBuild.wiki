## Logical
<details id="0">
<summary>Conditions</summary>

### - `and`
| Is met when                       | Accepts as value   |
|-----------------------------------|--------------------|
| All the nested conditions are met | List of conditions |

<details>
<summary>Usage examples</summary>

```yaml
- and:
    - block: stone
    - item: stick
- and:
    - block: stone
    - or:
        - x>: 100
        - z>: 100
    - not:
        dimension: overworld
```
</details>

### - `or`
| Is met when                                  | Accepts as value   |
|----------------------------------------------|--------------------|
| At least one of the nested conditions is met | List of conditions |

<details>
<summary>Usage examples</summary>

```yaml
- or:
     - block: stone
     - item: stick
- or:
     - block: stone
     - and:
          - x>: 100
          - z>: 100
     - not:
          dimension: overworld
```
</details>

### - `not`
| Is met when                     | Accepts as value |
|---------------------------------|------------------|
| The nested condition is not met | Condition        |

<details>
<summary>Usage examples</summary>

```yaml
- not:
     block: stone
- not:
     or:
        - item: [stick, stone]
        - y: 60
- not:
     enchant:
        id: fortune
        level: 3
```
</details>

</details>

## Blocks
<details>
<summary>Conditions</summary>

### - `block`
| Is met when                                                         | Accepts as value                                                             |
|---------------------------------------------------------------------|------------------------------------------------------------------------------|
| The provided block list contains the block at the action's position | - Identifier <br> - Tag <br> - Custom tag <br> - List of the above mentioned |

| Category                              | Block's position                                                          |
|---------------------------------------|---------------------------------------------------------------------------|
| `attackEntity`, `interactEntity`      | None, condition is not met                                                |
| `attackAny`, `interactAny`, `useItem` | If a block was hit - its position. Otherwise - none, condition is not met |
| `attackBlock`, `intractBlock`         | Hit block's position                                                      |
| `placeBlock`                          | Expected placement position                                               |

<details>
<summary>Usage examples</summary>

```yaml
- block: stone
- block: minecraft:stone
- block: examplemod:shiny_stone
- block: "#crops" # Tag
- block: "##favorite" # Custom tag
- block: [stone, examplemod:shiny_stone, "#crops", "##favorite"]
```
</details>

### - `blockBelow` `blockAbove` `blockNorth` `blockSouth` `blockWest` `blockEast`
| Is met when     | Accepts as value |
|-----------------|------------------|
| Same as `block` | Same as `block`  |

| Direction      | Block's position                   |
|----------------|------------------------------------|
| `blockBelow`   | Same as `block` but +1 block down  |
| `blockAbove`   | Same as `block` but +1 block up    |
| `blockNorth`   | Same as `block` but +1 block north |
| `blockSouth`   | Same as `block` but +1 block south |
| `blockWest`    | Same as `block` but +1 block west  |
| `blockEast`    | Same as `block` but +1 block east  |

<details>
<summary>Usage examples</summary>

```yaml
- blockBelow: stone
- blockAbove: minecraft:stone
- blockNorth: examplemod:shiny_stone
- blockSouth: "#crops" # Tag
- blockWest: "##favorite" # Custom tag
- blockEast: [stone, examplemod:shiny_stone, "#crops", "##favorite"]
```
</details>

### - `replaceBlock`
| Is met when                                   | Accepts as value                                                                                                                                              |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Placing a block will replace the existing one | - `true` - condition is met if the block at the position will be replaced <br> - `false` - condition is met if the block at the position will not be replaced |

| Category     | Block's position                                                          |
|--------------|---------------------------------------------------------------------------|
| `placeBlock` | Expected placement position                                               |
| Any other    | None, condition is not met                                                |

<details>
<summary>Usage examples</summary>

```yaml
- replaceBlock: true
- replaceBlock: false
```
</details>

### - `blockState`
| Is met when                                      | Accepts as value                                                |
|--------------------------------------------------|-----------------------------------------------------------------|
| The block has the  specified state and its value | - Key-value `state_name: state_value` <br> - Key-List of values |

<details>
<summary>Usage examples</summary>

```yaml
- blockState:
    age: 7
- blockState:
    age: [1, 2, 3]
- blockState:
    waterlogged: false
- blockState:
    type: lower
```
</details>

</details>

## Items
<details>
<summary>Conditions</summary>

### - `item`
| Is met when                                   | Accepts as value                                                             |
|-----------------------------------------------|------------------------------------------------------------------------------|
| The provided item list contains the held item | - Identifier <br> - Tag <br> - Custom tag <br> - List of the above mentioned |

<details>
<summary>Usage examples</summary>

```yaml
- item: stick
- item: minecraft:stone
- item: examplemod:shiny_stick
- item: "#hoes" # Tag
- item: "##favorite" # Custom tag
- item: [stick, examplemod:shiny_stick, "#hoes", "##favorite"]
```
</details>

### - `enchant`
| Is met when                                                               | Accepts as value                                                             |
|---------------------------------------------------------------------------|------------------------------------------------------------------------------|
| The held item contains the specified enchantment                          | - Identifier <br/> - Tag <br/> - Custom tag                                  |
| The held item contains the specified enchantment with the specified level | `id`:<br/> - Identifier <br/> - Tag <br/> - Custom tag <br/>`level`: Integer |

<details>
<summary>Usage examples</summary>

```yaml
- enchant: silk_touch
- enchant:
    id: fortune
    level: 3
```
</details>

### - `customName`
| Is met when                                                                                                                                     | Accepts as value                                                      |
|-------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|
| The held item has the specified custom name                                                                                                     | Text                                                                  |
| `regex: false`: The held item has the specified custom name<br/> `regex: true`: The held item's custom name matches the specified regex pattern | `regex`: `true`/`false`<br/> `name`:<br/> - Text<br/> - Regex pattern |

> Note: you can use [regex101.com](https://regex101.com/) website for testing regex patterns

<details>
<summary>Usage examples</summary>

```yaml
- customName: My sword
- customName:
    regex: false
    name: My sword
- customName:
    regex: true
    name: ".*\b[eE]vent\b.*"
```
</details>

</details>

## Coordinates
<details>
<summary>Conditions</summary>

### - `x` `y` `z`
| Is met when                                                             | Accepts as value                               |
|-------------------------------------------------------------------------|------------------------------------------------|
| The provided value list contains the action position's x/y/z coordinate | - Integer<br/> - List of integers              |
| The action position's x/y/z coordinate is within the specified range    | - `min..max`<br/> - `min:max`<br/> - `min~max` |

| Category         | Action's position                  |
|------------------|------------------------------------|
| `attackAny`      | Hit target's position              |
| `attackBlock`    | Hit block's position               |
| `attackEntity`   | Hit entity's position              |
| `interactAny`    | Interacted block/entity's position |
| `interactBlock`  | Interacted block's position        |
| `interactEntity` | Interacted entity's position       |
| `useItem`        | Player's position                  |
| `placeBlock`     | Expected placement position        |

<details>
<summary>Usage examples</summary>

```yaml
- x: 50
- y: -50
- z: [-20, 30, 40]
- x: 20..30
- y: -10..-5
- z: -160..160
- x: 60~80
- y: -100:120
```
</details>

### - `player_x` `player_y` `player_z`
| Is met when                                                             | Accepts as value                               |
|-------------------------------------------------------------------------|------------------------------------------------|
| The provided value list contains the player position's x/y/z coordinate | - Integer<br/> - List of integers              |
| The player position's x/y/z coordinate is within the specified range    | - `min..max`<br/> - `min:max`<br/> - `min~max` |

| Action's position |
|-------------------|
| Player's position |

<details>
<summary>Usage examples</summary>

```yaml
- player_x: 50
- player_y: -50
- player_z: [-20, 30, 40]
- player_x: 20..30
- player_y: -10..-5
- player_z: -160..160
- player_x: 60~80
- player_y: -100:120
```
</details>

### - `x>` `y>` `z>` `player_x>` `player_y>` `player_z>`
| Is met when                                                                | Accepts as value |
|----------------------------------------------------------------------------|------------------|
| The action position's x/y/z coordinate is greater than the specified value | Integer          |

| Variation   | Action's position                        |
|-------------|------------------------------------------|
| `x`/`y`/`z` | Same as `x`/`y`/`z`                      |
| `player_*`  | Same as `player_x`/`player_y`/`player_z` |

<details>
<summary>Usage examples</summary>

```yaml
- x>: 500
- y>: -50
- z>: 500
- player_x>: 500
- player_y>: -50
- player_z>: 500
```
</details>

### - `x>=` `y>=` `z>=` `player_x>=` `player_y>=` `player_z>=`
| Is met when                                                                            | Accepts as value |
|----------------------------------------------------------------------------------------|------------------|
| The action position's x/y/z coordinate is greater than or equal to the specified value | Integer          |

| Variation   | Action's position                        |
|-------------|------------------------------------------|
| `x`/`y`/`z` | Same as `x`/`y`/`z`                      |
| `player_*`  | Same as `player_x`/`player_y`/`player_z` |

<details>
<summary>Usage examples</summary>

```yaml
- x>=: 500
- y>=: -50
- z>=: 500
- player_x>=: 500
- player_y>=: -50
- player_z>=: 500
```
</details>

### - `x<` `y<` `z<` `player_x<` `player_y<` `player_z<`
| Is met when                                                              | Accepts as value |
|--------------------------------------------------------------------------|------------------|
| The action position's x/y/z coordinate is lower than the specified value | Integer          |

| Variation   | Action's position                        |
|-------------|------------------------------------------|
| `x`/`y`/`z` | Same as `x`/`y`/`z`                      |
| `player_*`  | Same as `player_x`/`player_y`/`player_z` |

<details>
<summary>Usage examples</summary>

```yaml
- x<: 500
- y<: -50
- z<: 500
- player_x<: 500
- player_y<: -50
- player_z<: 500
```
</details>

### - `x<=` `y<=` `z<=` `player_x<=` `player_y<=` `player_z<=`
| Is met when                                                                          | Accepts as value |
|--------------------------------------------------------------------------------------|------------------|
| The action position's x/y/z coordinate is lower than or equal to the specified value | Integer          |

| Variation   | Action's position                        |
|-------------|------------------------------------------|
| `x`/`y`/`z` | Same as `x`/`y`/`z`                      |
| `player_*`  | Same as `player_x`/`player_y`/`player_z` |

<details>
<summary>Usage examples</summary>

```yaml
- x<=: 500
- y<=: -50
- z<=: 500
- player_x<=: 500
- player_y<=: -50
- player_z<=: 500
```
</details>


</details>

## Player
<details>
<summary>Conditions</summary>

### - `gameMode`
| Is met when                          | Accepts as value                                                     |
|--------------------------------------|----------------------------------------------------------------------|
| The player in the specified gamemode | - `creative`<br/> - `survival`<br/> - `adventure`<br/> - `spectator` |

<details>
<summary>Usage examples</summary>

```yaml
- gameMode: creative
- gameMode: survival
```
</details>

### - `hand`
| Is met when                                | Accepts as value                |
|--------------------------------------------|---------------------------------|
| The action is done with the specified hand | - `MAIN_HAND`<br/> - `OFF_HAND` |

<details>
<summary>Usage examples</summary>

```yaml
- hand: main_hand
- hand: MAIN_HAND
- hand: off_hand
- hand: OFF_HAND
```
</details>

### - `isShiftKeyDown`
| Is met when                       | Accepts as value        |
|-----------------------------------|-------------------------|
| The player has the shift key down | - `true`<br/> - `false` |

<details>
<summary>Usage examples</summary>

```yaml
- isShiftKeyDown: true
- isShiftKeyDown: false
```
</details>

### - `isCrouching`
| Is met when             | Accepts as value        |
|-------------------------|-------------------------|
| The player is crouching | - `true`<br/> - `false` |

<details>
<summary>Usage examples</summary>

```yaml
- isCrouching: true
- isCrouching: false
```
</details>

</details>

## World
<details>
<summary>Conditions</summary>

### - `dimension`
| Is met when                                      | Accepts as value                                                  |
|--------------------------------------------------|-------------------------------------------------------------------|
| The player is in one of the specified dimensions | - Identifier <br> - Custom tag <br> - List of the above mentioned |

<details>
<summary>Usage examples</summary>

```yaml
- dimension: overworld
- dimension: the_nether
- dimension: minecraft:the_end
- dimension: overworld_caves
- dimension: "##bad_dimensions" # Custom tag
- dimension: [the_nether, the_end]
```
</details>

### - `biome`
| Is met when                                            | Accepts as value                                                             |
|--------------------------------------------------------|------------------------------------------------------------------------------|
| The action's position is in one of the specified biome | - Identifier <br> - Tag <br> - Custom tag <br> - List of the above mentioned |

<details>
<summary>Usage examples</summary>

```yaml
- biome: plains
- biome: examplemod:black_desert
- biome: "#forests" # Tag
- biome: "##favorite_biomes" # Custom tag
- biome: [plains, "#forests", "##favorite_biomes"]
```
</details>

### - `isSingleplayer`
| Is met when                           | Accepts as value        |
|---------------------------------------|-------------------------|
| The player is in a singleplayer world | - `true`<br/> - `false` |

<details>
<summary>Usage examples</summary>

```yaml
- isSingleplayer: true
- isSingleplayer: false
```
</details>

</details>

## Entities
<details>
<summary>Conditions</summary>

### - `entity`
| Is met when                                                                  | Accepts as value                                                             |
|------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| The provided entity list contains the entity that was hit or interacted with | - Identifier <br> - Tag <br> - Custom tag <br> - List of the above mentioned |

<details>
<summary>Usage examples</summary>

```yaml
- entity: villager
- entity: minecraft:cow
- entity: "#c:boats" # Tag
- entity: "##animals" # Custom tag
- entity: [villager, cow, pig, "#c:boats"]
```
</details>

</details>
