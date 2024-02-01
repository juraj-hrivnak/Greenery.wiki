# Plants

Valid types of plants:

- **Emergent**
- _Submerged_
  - **Kelp-Like**
  - **Tall**
- _Upland_
  - **Tall**

# Creating Custom Plants

To create a new plant, you need to do the following things:

1. Pick a type of plant you want to make.

2. Create a Plant JSON Config File for the plant.
    - To do that, create a new file with the name of the plant and the `.json` extension.
    - Note that uppercase file names are supported. \
    _For example:_ if your file looks like this: `MyCustomPlant.json`, Greenery will register a plant with ID: `greenery:my_custom_plant`.

3. Use a Resource Loader or a custom resource pack to load textures.
    - Using Resource Loader:
      - Greenery resources are located in `.minecraft/resources/greenery`