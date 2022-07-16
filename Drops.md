# How to use
The format for the drops config is following:
```kotlin
(itemStack) mod_name:item_name:count | (chance) 0.0 - 1.0 | (blockState) key=value,key=value
```
1. **(itemStack)** - First two parameters are required, and the third is optional.
2. **(chance)** - Always required.
3. **(blockState)** - Optional. It can have an unlimited amount of properties.
- The vertical bar, `|`, is required between every parameter.

Required types:
```kotlin
ResourceLocation:Int | Double | IBlockState
```

# Examples
Adds one `minecraft:diamond` with a `100%` chance to drop when the plant has `age=3` property.
```kotlin
minecraft:diamond | 1.0 | age=3
```
***

Adds three `minecraft:diamond`s with a `50%` chance to drop.
```kotlin
minecraft:diamond:3 | 0.5
```
***

Drops the default item for the plant with a `100%` chance when the plant has `age=3` and `single=false` properties.  
For example, for cattail default item would be cattail. 😛
```kotlin
$defaultItem | 1.0 | age=3,single=false
```
***

Drops the default seed item defined by forge with a `20%` chance. It should be compatible with all the mods altering default seeds. (For example [CraftTweaker](https://docs.blamejared.com/1.12/fr/Vanilla/Recipes/Seeds).)
```kotlin
$defaultSeeds | 0.2
```
***

As you can see, spaces don't matter.
```kotlin
minecraft  : diamond   |1. 0  |age=3
```
Go wild with your configuration!