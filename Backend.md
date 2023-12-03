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

    class Division {
        String name
        String rules
        int matchDurationInSeconds
        int playersOnTheField
    }
}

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

- should I include every setter and getter? 
    - no but maybe mention it

real-time match management flow chart
    - pseudo code

```
GROUP_COUNT = INPUT()

PARTICIPANTS = INPUT() //linkedList
N = PARTICIPANTS.length()

SEEDING = new ArrayList<ArrayList>()
GROUP = 0

while N > 0: 
    RANDOM_N = RANDOM() * N 
    SELECTED = PARTICIPANTS[RANDOM_N]

    SEEDING[GROUP % GROUP_COUNT].push(SELECTED)

    PARTICIPANTS.remove(RANDOM_N) //to avoid selecting a duplicate participant
    GROUP++
    N--
``` 