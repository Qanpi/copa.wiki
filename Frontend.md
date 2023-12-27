Home page

```mermaid
flowchart LR
    notifs(Notifications)

    home((Home page)) --> tournament[/Tournament\]

    home --> profile(User profile)
    subgraph current/running tournament
    tournament --> parts(Participants)
    tournament --> fixts(Matches)
    tournament --> groups(Group stage)
    tournament --> bracket(Playoff bracket)
    tournament --> rules(Rules)
    fixts --> match(Match page)
    end

    home --> match
    home --> team(Team profile)

    home --> alltime[/All-time\]
    alltime --> hof(Hall of Fame)
    alltime --> allteams(All teams)

    parts --> team
    match --> team
    team <--> profile

    home --> dashboard(Admin dashboard)
    subgraph admin
    dashboard --> wheel(Drawing wheel)
    dashboard --> struct(Bracket creation)
    end

    home --> about(About)
```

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

then user journey for in-depth detail

live match running
-> best represented by sequence diagram? 

```mermaid
flowchart TB
    start((Match))
    --> live[/Organizers begins live broadcast./]
    %%--> status[MATCH.status = 'Running']
    --> elapsed[ELAPSED = 0 //seconds] 
    --> freq[UPDATE_FREQUENCY = 5 //seconds] 
    --> duration[DURATION = MATCH.end - MATCH.start]
    subgraph runs every second
    duration --> score[/Listen for updates in match score./]
    score --> time[ELAPSED = ELAPSED + 1]
    --> db{ELAPSED % UPDATE_FREQUENCY == 0} --> |Yes| update[Send updated score and elapsed time to server.]
    db --> |No| loop
    update --> loop
    loop{ELAPSED < DURATION} --> |Yes| score
    end
    loop --> |No| last[Confirm results.] 
    --> finish(("Match complete"))
```
