# Creating Custom Plants

To create a new plant, please follow these steps:

1. Create a Plant JSON Config File for the plant.
    - To do that, create a new file with the name of the plant and with the `.json` extension, in the respective folder.
      ```
      📂 plants
      ┣━━━ 📂 emergent
      ┃    ┗━━━ 🌿
      ┣━━━ 📂 submerged
      ┃    ┣━━━ 📂 kelp_like
      ┃    ┃    ┗━━━ 🌿
      ┃    ┗━━━ 📂 tall
      ┃         ┗━━━ 🌿
      ┗━━━ 📂 upland
           ┗━━━ 📂 tall
                ┗━━━ 🌿
      ```
      🌿 represents a place in the [File structure](https://github.com/juraj-hrivnak/Greenery/wiki#file-structure) where you can create a new Plant JSON Config File.
    - Note that uppercase file names are supported. \
    _For example:_ if your file looks like this: `MyCustomPlant.json`, Greenery will register a plant with ID: `greenery:my_custom_plant`.

2. Use a Resource Loader or a custom resource pack to load textures.
    - Using Resource Loader:
      - Greenery resources are located in `.minecraft/resources/greenery`