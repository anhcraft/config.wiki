# Top-down architecture

```mermaid
flowchart BT
  Platform((Platform))
  Platform -->|Deserialize| POJO
  POJO -->|Serialize| Platform
  Platform -->|Serialize| Wrapper
  Wrapper -->|Deserialize| Platform
  Platform -->|Generate| ConfigDoc
  subgraph Wrapper
    YAML
    JSON
    Other-format
  end
```

```mermaid
flowchart TD
    subgraph Platform
        subgraph Core
          BITA(Built-in Type Adapters)
          BPrP(Built-in Pre-Processors)
          BPoP(Built-in Post-Processors)
        end
        subgraph Extensions
          Type-Adapters
          Pre-Processors
          Post-Processors
        end
    end
```

# Terms
- Core: The core contains foundation blocks
- Platform: A platform is built on top of the core and contains specialized components
- Wrapper: The wrapper is a common configuration container working on top of different configuration formats
- Type Adapter: A type adapter defines the serialization and deserialization process of a specific Java class
- Pre-processor: An event handler called before the (de)serialization
- Post-processor: An event handler called after the (de)serialization