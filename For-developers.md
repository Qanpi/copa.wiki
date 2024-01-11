# Overview
At a high level of abstraction, Copa distills into three layers:  
1. Front-end
2. Back-end
3. The bridge between the two

In this documentation, we will start with a high-level overview of the Copa functionality and how it's presented to the user, gradually building towards a more granular dive into how data is stored and what algorithms are present. We will also examine the development workflow, and how you may contribute to the project.

### Disclaimer
Before we begin, it's helpful to understand what Copa actually does, as outlined in the README on the main page. In addition, if there's anything you find unclear throughout, please don't hesitate to contact me so that I can improve the documentation.

# Front-end
To begin with, below is a crude representation of the Copa front-end. More specifically, each rounded rectangle represents a separate page on the website (URL address). Arrows represents links, i.e. how users may navigate the application. Trapezoids are intended to group some pages into broader categories (drop-down menus in the app).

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

Notice that the namespaces with a highlighted background (+ 'notifications') are the ones that change from tournament to tournament. The remaining pages are visible to the users at all times.


## What is shown on the pages
Most pages have conditional logic to determine what to display at a given timepoint. This is not directly reported in the documentation for all such occurences, but below is an example of the particularly overloaded home page. 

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
It's good to familiarize yourself with this style of diagrams as they will be used further down to illustrate algorithms. The notation employed is in correspondance with the [IB guidelines](https://ib.compscihub.net/wp-content/uploads/2015/09/Flowcharts-Guide-1-NEW.pdf).

## Design style
Copa is designed around 4 vibrant colors: 

In addition, you may find an AdobeXD file outlining the page layouts here. Below is a picture to give a rough idea, and of course the most up-to-date resource is the application itself.



## Technologies used
The front-end is built with React.js, in Typescript. If you're looking to contribute, it's recommended you familiarize yourself with [state management](https://react.dev/learn/managing-state) and [typing](https://www.typescriptlang.org/docs/handbook/2/basic-types.html). 

Currently, there are no automated tests on the front-end (besides those in production :) ), but this will be a priority for me once I get to it.

# Back-end 
We are now ready for a deeper glance into the back-end. The class diagram below represents the main entities found in Copa, most of them stored in the database under their respective collections. 

![Alt text](Backend.md-1.svg)
The diagram may seem overwhelming at first sight, but we will break our analysis of it into smaller pieces, guided by the rectangular borders (namespaces).

First, consider the TeamManagement namespace whose sole responsibility is to keep track of all the created teams. Once a user makes a team (we will examine this process in detail later), that instance of the Team object is saved to the database, with the user inputted details, e.g. name.

The UserManagement namespace is similar in its purpose, but for keeping track of all the registered users. It also stores some preferences (e.g. whether the profile should be visible to other users) and roles in case the user happens to be an admin.

You'll notice (by the arrows between the Team and User blocks) that many users can be a part of one team, but only one user (the manager) can manage a single team, i.e. two managers are not allowed.

Moving forwards, the TournamentManagement namespace is responsible for everything tournament related besides the actual games and statistics. In other words, it holds metadata such as registration dates, organizer name, current tournament state, etc. In addition, a single tournament can have multiple divisions which is to allow categories like men's, women's, newbies, etc. all in one Copa.

Finally, the TournamentRunning namespace takes care of everything to do with the games, statistics, pairings, and so on. This chunk of logic is to a great extent handled by the brackets-manager package, with some tweaks to allow for match scheduling and LIVE updates. 

In the center, the deceptively small Participant object ties everything together: division, team, and match scores. While it's possible to tie this directly to the team, the participant 'proxy' allows for a single team to have multiple participations across many Copas. In other words, a team is forever but a participant is only for the duration of a tournament. Despite that, this distinction is shown to a minimum to the user, so as not to confuse them. 

## Technologies used
The back-end is built with Node.js (Typescript), and Express as the web framework. If you're looking to contribute, understanding [types](https://expressjs.com/en/5x/api.html) and [HTTP servers](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/routes) is a good place to start.  

Additionally, the tests for backend functionality are written in [Jest](https://jestjs.io/). 


# Pillar functionality
We will now consider how both the front- and back-end interoperate to achieve some of the most prominent Copa functionality.

## General SPA architecture
As mentioned, Copa is a single-page application (SPA), meaning that the routing to different pages (moving between URLs) actually occurs client-side. In turn, the back-end/server acts as an API, allowing front-end Javascript requests to fill in dynamic information. This may sound confusing, but refer to the diagram below for an example.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server/API
    participant D as Database

    U->>B: Go to www.copadekuutio.com
    B->>+S: GET /
    S-->>B: Return "index.html"

    %%clarify what AJAx is and what data is being fetched
    activate B
    B->>+S: AJAX w/cookies
    S->>+D: Fetch e.g. tournament, user data...
    D-->>-S: 
    S-->>-B: Sanitized data
    deactivate B

    B-->>U: Render html with embedded data
```

Here, the user first opens the Copa home page in the browser, upon which that page (index.html) is returned by the server. All subsequent navigation and requests (e.g. to show upcoming matches, team profiles, etc.) will be dispatched from the client/browser to the API. It's the task of the API to find that information in the database and retrieve it to the user, where it will be placed in an appropriate location in the web page.

## User authentication and authorization
A more intricate flow of HTTP requests occurs when the user tries to login/register for the application. In this case, a third party--namely a Google server--is involved to fulfill the OAuth2.0 protocol. 

> [!NOTE] 
> Using OAuth2.0 via Google removes the need for proprietary management of passwords and logins, which is something I didn't want to venture into because of security risks/leaks. At the same time, it means the app sees the user's Google profile details (see below for exact specs), and potentially excludes those without a Google account (though this is rare nowadays).

A lot of the nitty-gritty of the OAuth2.0 protocol is handled by passport-js. Thus, it is not crucial to understand this part of the app, but I was curious to understand and so documented the steps anyways.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Browser
    participant S as Server/API
    participant O as Google OAuth2.0
    participant D as Database

    U->>B: Go to www.copadekuutio.com/login
    B->>S: 1. GET /login

    S-->>B: Redirect to authorization server

    B->>O: 2. Request authorization code (AC)
    O-->>B: Redirect to Google login page

    B->>O: 3. Authenticate via Google account

    break if the authentication fails
        O-->>S: Reason for failure
        S-->>B: Redirect to login failed page
    end

    O-->>S: Redirect to callback URL with AC
    S->>O: 4. Exchange AC for an access token and user profile 
    O-->>S: Respond with token and profile

    alt user does not exist in database
        S->>D: Save user to database
    else user already registered
        S->>D: Request user from database
        D-->>S: User profile
    end

    S-->>B: Store session cookie, redirect to home page

    B-->>U: Render home page with user detail 
```

In short, logging in redirects the user to an official Google login page, after which they sign in in the same way as to their Google account. This response is ultimately used to receive an access token and user profile details (e.g. name, avatar etc.). 

Next, Copa checks if a user with that unique Google ID already exists in the Copa database, and if not, creates one with the username provided by Google. Crucially, it is possible to change your username for Copa afterwards, and at no other point is your Google ID disclosed. Passwords or any other sensitive data _never_ pass through Copa. 

## Team creation
Once a user is registered, they may choose to create or join a team. We will examine the former scenario first. 

On the front-end, the user is presented with a form asking for basic information to create a team.
![Alt text](team_create-1.png)
The actual validation happens on the back-end when the user clicks 'create', i.e. when the form is submitted in a POST request. However, some of the same logic is mimiced client-side to avoid sending unnecessary requests. For instance, the form won't go through unless a valid team name and phone number have been entered. 

Despite that, checking that the team name is unique happens on the back-end (since it's necessary to contact the DB), and so returns an HTTP error code which is caught and displayed on the front end, as so,
![Alt text](team_create_same_name_error.png)

### Why does the team name have to be unique? 
Most entities in Copa can co-exist with the same names, since their primary identifier is an ObjectId, which looks something like ```65432eec3fafa42945d69409```. However, teams are unique in the sense that they are identified by the name given to them.

This is a little trickier to handle in code, but is a compromise for user comfort. Instead of having to navigate to links like 

```
https://copadekuutio.azurewebsites.net/tournament/matches/65432eec3fafa42945d69409
```

where the ObjectID is used to locate the match, the links to a team profile can be of the following format:

```
https://copadekuutio.azurewebsites.net/teams/Tinpot
```

> [!NOTE]
> Because of their placement in links, it's important to ensure that no URI unsafe characters are allowed in team names, and those that are, are appropriately encoded.

## Invite links 
Once a registered user creates a team, they automatically become its manager, allowing them to invite other members and register for tournaments on behalf of the team. 

On the front-end, this is done by requesting an invite link that the manager can distribute to their friends.
![Alt text](/img/invite_token.png)

On the backend, this link is generated as follows: 
1. Verify the user requesting to generate the link is a manager (or admin)
2. Generate a secret 16-byte token to later verify a member trying to join a team is authorized to do so. In essence, this token acts like a key.
3. Set the expiry date of the token to one day after which the link to join will no longer work.

Here's a peek into how this is implemented in code:
https://github.com/Qanpi/copa/blob/a0109f3153710e54059c711406134d752dfb425f/server/controllers/teamsController.ts#L159-L179 

In turn, here's an example of such a link: ```copadekuutio.azurewebsites.net/team/join?name=Tinpot&token=TpXrmDk5I1kiAOwTgu3CVQ```

Once a user follows the link and confirms the desire to join the team, the token and expiry date will be verified. Additionally, they must not already be in a team. 

## The structure of a Copa tournament
Not surprisingly, Copa tournaments have a [unique structure]() that is good to understand before further exploration. In code, a tournament can be in one of five unique states at a time: 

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

A tournament is kickstarted when it is first created, and completes when the organizer posts a tribute to the winning team.

Furthermore, moving between each state requires some pre-conditions to be met. For instance, it makes no sense to move to the group stage if you don't have at least 2 registered participants.

 This transition process is captured in the flowcharts below which represent the decisions and actions to be carried out by the organizer so as to move between the five states mentioned above.

```mermaid
flowchart TB
    begin(( ))
    --> org[/Organizer name and contacts/]
    --> finish((Kickstart))
```
1. No tournament -> Kickstart

The tournament is considered to have been kickstarted once the organizer enters their contacts and hits 'create'. 

```mermaid
flowchart TB
    begin(("Kickstart"))
    --> p0["Schedule registration"]
    --> End(("Registration"))
```
2. Kickstart -> Registration

The tournament is in registration once the organizer sets the dates for the beginning and end of the registration period. 


```mermaid
flowchart TB
    id0(("Registration"))
    --> q1{Has registration passed?}

    q1 --> |Yes| q2{>2 participants?} 
    q1 --> |No| q3{End registration early?}

    q3 --> |Yes| q2
    q3 --> |No| id0

    q2 --> |Yes| id1((Group stage))
    q2 --> |No| id0
```
3. Registration -> Group stage

Moving to the group stage can be done at any time (even if registration still hasn't ended), as long as there are technically at least 2 participants necessary to a run a tournament. 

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

> [!NOTE]
> It's not a precondition for matches to be scheduled in order to procede to the bracket stage. This is because the application doesn't need to care about schedules, as long as all results/scores have been reported to compute team standings/rankings.

4. Group stage -> Bracket

Once the groups have been assigned with the fortune wheel, moving to the next stage (bracket) is just a matter of filling out all the round-robin matches' results, so that standings are available.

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


> [!NOTE] 
> In a similar manner to the above, completing the schedule is not required.


5. Bracket -> Completion

Finally, to complete the tournament all play-off matches must be scored, and a winner verified by the organizer, upon which that team will be mentioned in the hall of fame.


## Tournament management
The organizer is responsible for guiding the tournament through the stages outlined above. To make this process easier, Copa provides a separate UI with admin functionality.

### Dashboard
The dashboard is a place that contains all the relevant information about the current stage of the tournament. For instance, if it's registration period, the dashboard will allow the organizer to change the registration dates and display all the currently registered participants, as so.

![Alt text](img/dashboard.png)

The panel will also report any errors preventing the procession to the next stage until resolved. This validation is currently done client-side, but should probably be refactored to the back-end. It's also a little fragile, i.e. prone to breaking in case of refactoring. 

### Drawing groups 
This functionality allows the organizer to produce groups for the group stage via RNG and manually adjust them if necessary. The logic for this mostly lives on the front-end, and later sends a request to the server to persist this information. 

![Alt text](img/draw_dnd.png)

In addition, the draw can be manually adjusted by drag-and-drop with help of Dragula. This functionality messes with the HTML DOM by using [data attributes](). 

### Match scheduling
After a group (or bracket) stage has been created, the organizer is able to schedule matches via a comprehensive timeline, and later run them in real-time.

The initial scheduling is handled on the front-end with help of [react-calendar-timeline]() and PATCH requests to the server to update the match beginning and ending times when the organizer drags these in the timeline. Because otherwise hundreds of requests would be sent in the middle of dragging, [debouncing]() is implemented. 

The takeaway here is to understand that each match has a start and end date/timestamp. The duration of the match is derived as the difference between the two. This will help us understand the process of running a match in real-time.

### LIVE match updates
When the organizer chooses to begin a match, 

# Development workflow

## Exception handling

### Front-end
On the front-end, most exceptions come from. Hence, 

## Testing

## Git-flow

## Deployment

# Security and privacy

## DDoS protection

## User data handling

## Analytics and data collection