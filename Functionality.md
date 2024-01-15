## Contents


## Team creation
Once a user is registered, they may choose to create or join a team. We will examine the former scenario first. 

On the front-end, the user is presented with a form asking for basic information to create a team.

![Alt text](img/team_create-1.png)

The actual validation happens on the back-end when the user clicks 'create', i.e. when the form is submitted in a POST request. However, some of the same logic is mimiced client-side to avoid sending unnecessary requests. For instance, the form won't go through unless a valid team name and phone number have been entered. 

Despite that, checking that the team name is unique happens on the back-end (since it's necessary to contact the DB), and so returns an HTTP error code which is caught and displayed on the front end, as so,

![Alt text](img/team_create_same_name_error.png)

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

![Alt text](img/invite_token.png)

On the backend, this link is generated as follows: 
1. Verify the user requesting to generate the link is a manager (or admin)
2. Generate a secret 16-byte token to later verify a member trying to join a team is authorized to do so. In essence, this token acts like a key.
3. Set the expiry date of the token to one day after which the link to join will no longer work.

Here's a peek into how this is implemented in code:
https://github.com/Qanpi/copa/blob/a0109f3153710e54059c711406134d752dfb425f/server/controllers/teamsController.ts#L159-L179 

In turn, here's an example of such a link: ```copadekuutio.azurewebsites.net/team/join?name=Tinpot&token=TpXrmDk5I1kiAOwTgu3CVQ```

Once a user follows the link and confirms the desire to join the team, the token and expiry date will be verified. Additionally, they must not already be in a team. 

## Admin dashboard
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

The takeaway here is to understand that each match has a start and end date timestamp. The duration of the match is derived as the difference between the two. This will help us understand the process of running a match in real-time.

### LIVE match updates
When the organizer chooses to begin a match, 