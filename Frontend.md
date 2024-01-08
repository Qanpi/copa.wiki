Home page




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
