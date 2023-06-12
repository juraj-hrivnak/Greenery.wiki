# `worldGen` Configuration

```kotlin
dimension (Int) | condition* | generationChance (Double) | patchAttempts (Int) | plantAttempts (Int)
```

  - Where `condition` can be:

    - ```kotlin
      biome:modid:name (biome:ResourceLocation)
      ```

    - ```less
      type:name (type:BiomeDictionary.Type)
      ```

    - ```
      anywhere
      ```

## Examples

Config for Barley:
```less
0 | biome:biomesoplenty:pasture | 1.0 | 128 | 64
0 | type:dry | 0.5 | 1 | 8
0 | type:sparse | 0.5 | 1 | 8
```
You can also reverse it using `!` like it's done for Foxtail:
```less
0 | !type:savanna | 1.0 | 16 | 64
0 | !type:plains | 1.0 | 16 | 64
0 | !type:beach | 1.0 | 16 | 64
0 | !type:dry | 1.0 | 16 | 64
0 | !type:jungle | 1.0 | 16 | 64
```
Or use the keyword `anywhere`
```less
0 | anywhere | 0.5 | 8 | 32
```

