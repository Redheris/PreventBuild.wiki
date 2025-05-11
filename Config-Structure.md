First of all - configurations are distinguished by the "name" field, the file name doesn't matter.

## Basic Structure

Every config file has a similar structure:

```
name:<Required unique name, may contain spaces but must not contain "_">
break:
place:
other:
interactEntity:
attackEntity:
```

Any of the lines above except the "name" line can be ignored and skipped.

## Categories

Different categories defines different types of preventing behavior:
* break: when right-clicking a block.
* place: when left-clicking a block.
* other: when right- or left-clicking a block.
* interactEntity: when right-clicking an entity.
* attackEntity: when left-clicking an entity.

Each of them represents an "or" operator, so it should contain conditions or logical operators.

You can see complete list of conditions with descriptions on [this page](https://github.com/Redheris/PreventBuild/wiki/Conditions-List).

## Tabulation and commentaries

Conditions are being checked using logical operators: "and", "or" and "not". Right below lines such as "and:" and "or:" the mod
reads lines with the next tabulation level (number of \t characters at the beginning).

The config structure also supports comments - lines starting with "%" or "#", excluding tab and space characters.

## Example:

```
name: Example config
break:
	x>1240
	block:stone,grass_block
	item:iron_axe
place:
	and:
	% This will prevent placing inside the square [-100, *, -100]-[100, *,100] ([x, y, z])
		x:-100~100
		z:-100~100
	% Except placing obsidian blocks
		not:
			block:block.minecraft.obsidian
other:
	stripWood
```