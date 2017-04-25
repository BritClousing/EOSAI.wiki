## Contents

* AI Feelings Towards Players
* Historical Events
* War, Peace, Alliances (current + planning)
* SATE score
* Resigning
* Trade and Negotiation
* Player Communication

## AI Feelings Towards Players

The AI uses a variety of variables to decide what stance he is going to take towards other players. These variables include: Historical Events (past wars, trade), Current State (Alliances, Teammates, At War), the SATE score (a power calculation based on alliances and wars), and current military maintenance costs.

Classes:

* CEOSAIForeignRelationsState - Used to describe the foreign relations situation of the current AI Player.

* CEOSAIForeignRelationsSituation - Used to describe the foreign relations situation of each player

## Historical Events

Past events are stored in the system, so that the AI can "remember" what happened and adjust his feelings towards those players.

Classes:

* CEOSAIPlayerInteraction and all the derived classes are used for remembering past events.

