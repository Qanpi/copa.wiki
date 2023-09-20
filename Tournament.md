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

Main page
```mermaid
flowchart TB
    id00(("Main page"))
    --> t[/Tournament/]
    --> id0{"Is registration date set?"} -->|Yes| id1{"Did registration begin?"}
    id0 -->|No| id3[/"Registration will begin shortly."/] 
    id3 --> END(("end"))

    id1 --> |Yes| id2{"Did registration end?"} 
    id1 --> |No| id3

    id2 -->|Yes| id5{Is tournament over?} 
    id2 --> |No| id4[Offer registration prompt]
    id4 --> END
    id5 --> |Yes| id6[Display winner's tribute] 
    id5 --> |No| id7[Display current tournament state]
    id6 & id7 --> END
```



