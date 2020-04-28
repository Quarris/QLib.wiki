# Content Registration
**QLib** provides an easy way to register your **Item**s, **Block**s, **TileEntityType**s and _more_.  
## Usage
To use Content Registration create a class holding all your instances of the content you want to register.  
For example:  
```java
@BlockRegistry("modid") // This class can register blocks
@ItemRegistry("modid")  // This class can register items
public class ModContent {
  /* BLOCKS */
  public static final Block someBlock = new Block(...); // Valid
  public static Block someOtherBlock = new Block(...);  // Valid

  public Block notStaticBlock = new Block(...);         // Invalid. Fields must be static. Will not be registered
  private static Block privateBlock = new Block(...);   // Invalid. Fields must be public. Will not be registered

  /* ITEMS */
  // etc...

}
```
A class like this will automatically register the content from the fields.  

The **QLib** will set its own registry **IF** it has not been set before. The name that will be set is a composite of the **modid** provided in the annotation and the **fields name** _(lower case)_.  
So for example from above,  
`public static final Block someBlock = new Block(...)` will be registered as `modid:someblock`  

## Registries
Here is the list of available Registry Annotations:
- `ItemRegistry` for **Item**
- `BlockRegistry` for **Block**
- `TileRegistry` for **TileEntityType**
- `ContainerRegistry` for **ContainerType**

## Registry Handlers

There are Registry Handlers which can modify various aspects of the registry process for content using chainable methods.  
For example, by default any registered block creates a corresponding **BlockItem**, however you may not want it to do so.  
Simply at some point before the registry process (in the **Mod** or **Block** constructor for example) register new handler like so:
```java
    public FruitBlock(Properties properties) {
        super(properties.notSolid().variableOpacity().noDrops().doesNotBlockMovement());
        QLibApi.getBlockRegistryHandler(this)
                .noBlockItem()
                .register();
    }
```
Here is the list of available Registry Handlers:
- `ItemRegistryHandler` for **Item**
  - Disable or set custom models
- `BlockRegistryHandler` for **Block**
  - Disable or set custom **BlockItem**
  - Disable or set custom models
  - Disable or set custom loottable

