Welcome to the TravellerABM wiki!

The question being answered by this Agent Based Model (ABM) is:
* Can free traders be supported trade rules and Spinward Marches?
* If they can not survive, what constraints need to be relaxed for them to do so?

On a real world level, free traders do exist. While my father was working in West New Britain Province in Papua New Guinea, there was an island trader who made rounds and brought in goods that were not produced locally, but there was a market for on the islands. You could speak with the captain and he would buy stuff in Rabaul and bring it to you when he was next in your port. 

The system of constraints was designed by Mark Morrison to produce a state of being on the edge of bankruptcy. I say this because he wanted the players to be nearly desperate so that they would engage in adventure to make ends meet. It should be no surprise that such a set up will not result in an eigen state of a fleet of independent traders.

I initially thought of such an ABM while frequenting Traveller fora. People would postulate arguments that flew in the face of what ABMs say. Their assertions did not allow for any emergent behaviours that certainly arise in complex systems. I am joining this urge with the one of developing a mastery of the language R. I know that NetLogo is a more appropriate language that is purpose built for this exercise, but I want to become a better R programmer first.

I am going to do the work in stages. First get a model working with zero intelligence agents. Only common carrier rules. Use defined functions to model the interactions of the agents with their environment. Abstract away the code through these functions. Create a dashboard to monitor the progress of the agents. The basic agent is a captain and their ship. The environment are the space ports. The cargoes and passengers are the state. 

Later allow purchasing of cargoes as speculation, memories as to where they have been. Interaction with other captains and their ships. The choice of refined versus unrefined fuel.

Lastly to vary the assumptions of the LBBs. For example, the rules generate cargoes and passengers for when the ship arrives. How often and how much is generated. Currently it is like the lights turn off and everybody slumps into a coma when the ship jumps out of the system. There is only so much economic activity and thus only so much passengers and cargo. This leads to a carrying limit to a subsector. 

Another "unrealistic" assumption is the fixed common carrier rates, the fixed price per jump rather than price per parsec. I am sure others will become apparent through the modelling process.