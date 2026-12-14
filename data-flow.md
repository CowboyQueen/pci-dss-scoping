# Card Data Flow: Pump Fiction Inc.

```mermaid
flowchart LR
    subgraph Store["Each store, 30 sites"]
        PUMP[Pump card reader]
        PIN[PIN pad]
    end

    subgraph RT["Royale Tech MSP"]
    end

    subgraph CORP["Corporate, Azure and M365"]
    end

    subgraph BK["Big Kahuna Petroleum"]
    end

    PUMP -->|card data, unencrypted| NEXT1[???]
```