### What is Config?
Config is a configuration toolkit that:
- Provide advanced tools for configuration mapping
- Provide a fully-featured configuration schematic API
- Generate config documentation akin to Javadoc
- Allow integrating with other configuration library such as GSON, Jackson, SnakeYAML, etc

### Any libraries work similar to Config?
- [Jackson](https://github.com/FasterXML/jackson): A well-known data-processing toolkit that supports configuration mapping
- [Configurate](https://github.com/SpongePowered/Configurate): Another configuration library made by Sponge team
- _and others..._

### What are the differences between Config and other libraries?
- The core of Config does not support a specific configuration format (YAML, JSON, XML, etc). Instead, Config provides a generic support for 3rd libraries.
- Config contains various useful tools to work with configuration mapping that might not exist in other libraries
- Config integrates well with existing code without any additions
- Config assists cross-format support, e.g. converting from YAML to JSON and vice versa is at ease!

### This is how it works basically:
```mermaid
flowchart LR
    Object -->|Normalize| Dictionary -->|Serialize| Configuration
    Configuration -->|Deserialize| Dictionary -->|Denormalize| Object
```
- Config decouples the normal serialization work into twos:
  + Normalization: Config simplifies a complex object into a simple object
  + Serialization: 3rd libraries take this work by serializing into a text, a stream, etc

### What is complex and simple object?
- In the context of Config, a simple object has the type that is well-supported by various configuration format. For example, string, number, boolean, list and section are widely-supported.
- A complex object is any Java object, which also includes simple objects.

### The dictionary
The dictionary inherently is a map. It represents a section - which is a simple type. 

### Schema and property
- The schema depicts the structure of class. Class schema is created on demand (so it works with existing code including Java core libraries)
- To improve the performance, class schema is cached by default
- In a schema, there are properties. A property maps into a field declared in the class

### ConfigFactory
- The factory manages every stateful components within Config library. As Config is developed, one of its goal is extensibility.
- You can build a new factory and customize behavior of components similar to `GsonBuilder`