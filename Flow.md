Tournament states. 

```mermaid
    stateDiagram-v2 
        direction LR
        s0: Kickstart
        s1: Registration
        s2: Group stage
        s3: Bracket
        s4: Completed
        [*] --> s0 
        s0 --> s1
        s1 --> s2
        s2 --> s3
        s3 --> s4
        s4 --> [*]
```

tournament management
```mermaid
flowchart TB
    begin((No tournament))
    --> org[/Organizer name and contacts/]
    --> finish((Kickstart))
```

```mermaid
flowchart TB
    begin(("Kickstart"))
    %%--> io0[/"Tournament"/]
    --> p0["Schedule registration"]
    --> End(("Registration"))
```

```mermaid
flowchart TB
    id0(("Registration"))
    %%--> t[/"Tournament"/]
    --> q1{Has registration passed?}

    %%why two?
    q1 --> |Yes| q2{>2 participants?} 
    q1 --> |No| q3{End registration early?}

    %%part[/Participants/] --> q2

    q3 --> |Yes| q2
    q3 --> |No| id0

    q2 --> |Yes| id1((Group stage))
    q2 --> |No| id0
```

Group stage

```mermaid
flowchart TB
    begin(("Group stage"))
    --> p0[Draw teams into groups]
    --> p1[Schedule matches]
    --> p2[Update match results] --> p1

    p2 --> q1{Have all matches been played?}
    q1 --> |Yes| End((Bracket))
    q1 --> |No| p1
```

Bracket 
```mermaid
flowchart TB 
    begin((Bracket))
    --> p0[Create bracket]
    --> p1[Schedule matches]
    --> p2[Update match results]

    p2 --> q1{Have all matches been played?}
    q1 --> |Yes| p3 
    q1 --> |No| p1

    p3[Confirm winner] --> p4((Complete))
```