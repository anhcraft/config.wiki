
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
