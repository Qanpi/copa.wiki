Tournament states. 

```mermaid
    stateDiagram-v2
        s1: Registration
        s2: Group stage
        s3: Bracket
        [*] --> s1
        s1 --> s2
        s2 --> s3
        s3 --> [*]
```



