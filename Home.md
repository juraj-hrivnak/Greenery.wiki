# Welcome to the Greenery Wiki!

**Greenery**🌿 is a powerful **world-generation mod**.
1. It generates a **default set of plants**, which can be modified or disabled.
2. It is able to **create** and generate **custom plants**.

## Config

Greenery's config is located in `config/greenery/`.

To reload your `.json` configuration, run the command: `/greenery reload`.

<details open="true">
  <summary><h3>File structure</h3></summary>

  This is the Greenery config file structure:
  
  ```
   📂 greenery
   ┣━━━ ⚙️ config.cfg ← (Main config file)
   ┗━━━ 📂 plants ← (Plants config folder)
        ┣━━━ 📂 emergent
        ┃    ┗━━━ 🌿 your_plant.json ← (This is how you define custom plants)
        ┣━━━ 📂 submerged
        ┃    ┗━━━ [...]
        ┗━━━ 📂 upland
             ┗━━━ 📂 tall
                  ┗━━━ [...]
  ```

</details>

<details open="true">
  <summary><h3>Main config file</h3></summary>

  These are the global config options. They can also be modified through the config GUI in-game.

  1. `Remove Grass` \
    - Whether to remove the vanilla and Biomes O' Plenty grass or not. \
    - Default: `true`
  2. `Generate Plants From Bonemeal` \
    - Whether to grow new plants when using bonemeal or not. \
    - Default: `true`
  3. `Slowdown Modifier` \
    - Slows down the movement through plants. Higher = slower. \
    - Allowed range: `-100...100` \
    - Default: `0.1`
  4. `Generate Default Configs` \
    - Whether to generate default plant configs or not. \
    - Default: `true`

</details>

<details open="true">
  <summary><h3>Plant JSON config file</h3></summary>

  This is how _your_plant.json_ can look like:

  ```yml
  {
      "worldGen": [
          "0 | type:wet | 0.5 | 16 | 64",
          "0 | type:swamp | 0.5 | 16 | 64",
          "0 | type:lush | 0.5 | 16 | 64"
      ],
      "compatibleFluids": [
          "water"
      ],
      "hasOffset": true,
      "isSolid": true,
      "isHarmful": true,
      "drops": [
          "minecraft:diamond | 0.2"
      ]
  }
  ```

</details>

### Learn more...

  - [Configuring World Generation](https://github.com/juraj-hrivnak/Greenery/wiki/World-Gen)
  - [Configuring Drops](https://github.com/juraj-hrivnak/Greenery/wiki/Drops)
  - [Creating Custom Plants](https://github.com/juraj-hrivnak/Greenery/wiki/Plants)
