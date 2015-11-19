AI is mainly defined in the file "citadel/data/classes/bot_eval.cfg." 

Current AI is driven by an eval() system. That is to say, it has this function called eval() which return an evaluation value to tell how much of an advantage/disadvantage AI is having with the game state. A positive value means AI is advantageous, while a negative value means the opposite. AI will try out different combination of card plays, then "simulate" the game playing until the end of turn, then it will look at the game result and call eval() on it and see how it's doing.

**Current eval functions:**

1. The game state score is divided into 4 parts: player score, creature score, land score and loyalty score.

2. Player Score: Positive value for the controlled player and negative value for the opponent. Each life point from 1~20 worths 15 score, while each above worths 10. Each mana income worths 10, and the handsize worths 5 for each card. 

3. Creature Score: Positive value for the controlled player's creatures and negative value for the opponent's ones. For each creature, every life worths 4, attack worths 6, and there's a bonus score equal to the product of opponent's seal value of the lane and a factor determined by the distance the creature is from the endzone. 

4. Land Score: It's a tiny value for each land. The score is used to determine the position of the placement of the land, while whether it's feasible to play the land is determined by other board states. For example, placing Mine can enhance income, and playing Duskwind Obelisk can reduce opponents' creatures score.

5. Loyalty Score: Only considering the controlled player's loyalty levels. For each school, the score is 8/15/20/23/25 if the loyalty level is 1/2/3/4/>=5.

**Discard Strategy:** 

If a card costs 3 mana more than the current income, discard it.

If the summed number of non-spell cards in hand and cards to draw next turn is no more than 2, discard the most expensive ones.
