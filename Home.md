# Welcome to the Greenery Wiki!

**Greenery**🌿 is a powerful **world-generation mod**.
1. It generates a **default set of plants**, which can be modified or disabled.
2. It is able to **create** and generate **custom plants**.

## Config

This is the Greenery config file structure:

<details open>
 <summary>📂 <ins>greenery</ins></summary>
  &emsp;┣━━━ ⚙️ config.cfg &emsp;<sub><i>← The main config file</i></sub> <br>
  &emsp;┗━━━ 📂 plants <br>
  &emsp;&nbsp;&emsp;&emsp;┣━━━ 📂 emergent <br>
  &emsp;&nbsp;&emsp;&emsp;┃&nbsp;&nbsp;&nbsp;&emsp;┗━━━ 🌿 your_plant.json &emsp;<sub><i>← This is how you define custom plants!</i></sub> <br>
  &emsp;&nbsp;&emsp;&emsp;┣━━━ 📂 submerged <br>
  &emsp;&nbsp;&emsp;&emsp;┃&nbsp;&nbsp;&nbsp;&emsp;┗━━━ <b>[...]</b> <br>
  &emsp;&nbsp;&emsp;&emsp;┗━━━ 📂 upland <br>
  &emsp;&nbsp;&emsp;&emsp;&nbsp;&emsp;&emsp;┗━━━ 📂 tall <br>
  &emsp;&nbsp;&nbsp;&nbsp;&emsp;&emsp;&emsp;&emsp;&emsp;&emsp;┗━━━ <b>[...]</b>
</details>

This is how _your_plant.json_ can look like:

```json
{
    "worldGen": [
        "0 | type:wet | 0.5 | 16 | 64",
        "0 | type:swamp | 0.5 | 16 | 64",
        "0 | type:lush | 0.5 | 16 | 64"
    ],
    "compatibleFluids": [
        "water"
    ],
    "isSolid": true,
    "isHarmful": true,
    "drops": [
        "minecraft:diamond | 0.2"
    ]
}
```

To reload your `.json` configuration, run the command: `/greenery reload`

### Learn more...

  - [Configuring World Generation](https://github.com/juraj-hrivnak/Greenery/wiki/World-Gen)
  - [Configuring Drops](https://github.com/juraj-hrivnak/Greenery/wiki/Drops)
  - Adding Custom Plants
