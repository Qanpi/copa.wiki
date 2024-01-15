# Back-end 
The class diagram below represents the main entities found in Copa, most of them stored in the database under their respective collections. 

![Alt text](diagrams/Backend.md-1.svg)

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