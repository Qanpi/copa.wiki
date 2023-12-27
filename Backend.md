## Class diagram of all (or most) backend logic 

```mermaid
classDiagram
direction TB

namespace TournamentManagement {


    class RegistrationPeriod{
        Date from
        Date to
    }

    class TournamentState{
        <<enumeration>>
        Kickstart
        Registration
        Groups
        Bracket
        Complete
    }

    class Tournament{
        String name
        String organizerName

        %%elaborate on what number is 
        int number

        RegistrationPeriod registration
        TournamentState state
        Tournament getLatest()$
    }

    class Notification {
        String title
        String body
        Date createdAt
    }

    class Division {
        String name
        String rules
        int matchDurationInSeconds
        int playersOnTheField
    }
}

Tournament --o Notification
Tournament --o Division

namespace TournamentRunning {
    class ParticipantResult {
        String result
        int score
    }

    class Match {
        ParticipantResult opponent1
        ParticipantResult opponent2

        String location
        Date start
        Date end
        int elapsedSeconds
        begin()
        end()
        reset()
    }

    class Group {
        int number
    }

    class Round {
        int number
    }

    class StageType {
        <<enumeration>>
        round_robin
        single_elimination
    }

    class Stage {
        StageType type
        String name
        int number
        getSeeding()
        getStandings()
    }
}

ParticipantResult --> Participant

Match --> Round
Match --> Stage
Match --> Group
Round --> Group 
Round --> Stage
Group --> Stage

Stage --> Division : belongs to

class Participant {
    String phoneNumber

}

Participant "*" --> "1" Team : is registered as
Participant "*" --> "1" Division : is playing in

namespace TeamManagement {
    class InviteToken {
        String secret
        Date expiresAt
    }

    class Team {
        String name
        String bannerUrl
        InviteToken inviteToken

        getInviteToken()
        addUserViaInviteToken()
        removeUser()
    }
}

namespace UserManagement {
    %% for future can be referee
    class UserRole {
        <<enumeration>>
        Admin
    }

    class UserPreferences {
        boolean isProfilePublic
    }

    class User {
        String name
        UserRole role

        %%link to profile picture
        String avatarUrl

        UserPreferences preferences
    }
}


User "*" ..> "1" Team: is part of

Team "1" ..> "1" User: is managed by

```


### Pseudo code for drawing groups
```
GROUP_COUNT = INPUT()

//PARTICIPANTS is a linked list of all teams registered
N = PARTICIPANTS.length()

SEEDING = new ArrayList<ArrayList>()  //2D array of groups:participants
GROUP = 0

while N > 0: 
    RANDOM_N = RANDOM() * N 
    SELECTED = PARTICIPANTS[RANDOM_N]

    SEEDING[GROUP % GROUP_COUNT].push(SELECTED)

    PARTICIPANTS.remove(RANDOM_N) //to avoid selecting a duplicate participant
    GROUP++
    N--
``` 


### Pseudo code for bracket/play-off stage
```
//CODE BELOW GENERATES A BRACKET FROM THE BREAKING PARTICIPANTS
//i.e. if the breaking participants are ascribed a letter 
//to represent their group stage and a number to represent their position, then
//the bracket will be created as follows, with matches represented by connections
//A1 -------\
//A2 ---\    |
//B1 ---/    |
//B2 -------/
//C1 -------\
//C2 ---\    |
//D1 ---/    |
//D2 -------/


//BREAKING_PARTICIPANTS is an array of all teams going past group stage
N = BREAKING_PARTICIPANTS.length()

//STEP is the number of participants breaking per group
STEP = 2

I = 0
loop while I < N
    GROUP_TOPPER = BREAKING_PARTICIPANTS[I]
    NEXT_GROUP_BOTTOMER = BREAKING_PARTICIPANTS[I + STEP*2 - 1]

    BRACKET.push(GROUP_TOPPER)
    BRACKET.push(NEXT_GROUP_BOTTOMER)
    I = I + STEP*2

I = 2
loop while I < N 
    GROUP_TOPPER = BREAKING_PARTICIPANTS[I]
    PREV_GROUP_BOTTOMER = BREAKING_PARTICIPANTS[I - 1]

    BRACKET.push(GROUP_TOPPER)
    BRACKET.push(PREV_GROUP_BOTTOMER) 
    I = I + STEP*2
    
```
