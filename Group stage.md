## Group stage

The first games of Copa are played during the group stage which determines the teams that will procede to the knockouts/bracket, in style of the [FIFA World Cup](https://en.wikipedia.org/wiki/FIFA_World_Cup#Format). 

To begin the group stage, the organizer determines the number of groups to have.
> [!TIP]
> Generally, it's best to select an even number of groups since it makes for a better subsequent knockout/bracket stage.
> For example, if there are 15 registered teams, it makes sense to split them into 4 groups of sizes
> 4, 4, 4 and 3 participants. 

The teams are then randomly allocated into these groups by the organizer, with help of a roulette wheel, as shown below. 

![Alt text](img/draw_dnd.png)

Next, the teams are put through a [round-robin](https://en.wikipedia.org/wiki/Round-robin_tournament) tournament, meaning that each team in a group will play against every other team in the same group. This will provide relative rankings, and only a select number of teams will procede from each group, as decided by the organizer. The application will help preview and construct the bracket, as shown below. 

![Alt text](img/bracket_structure.png)

> [!TIP] 
> Generally, it's again best to select an even number of teams breaking. Continuing with the example above, 2 would be a good number of teams to procede from each group. 

### How are teams ranked within groups? 
Currently, Copa supports only one method of ranking for the group stage. 

Generally, each win earns the team 3 points, a draw is 1 point, and a loss is 0 points. In case of two teams having an identical number of points by the end of the group stage, the following steps (in order of preference) will determine the team breaking:
1. Result of a head-to-head match between the two teams.
2. [Goal difference](https://en.wikipedia.org/wiki/Goal_difference).
3. Total number of scored goals.
4. Fair play points, i.e. the team with fewest warnings will procede.
5. Coin flip.