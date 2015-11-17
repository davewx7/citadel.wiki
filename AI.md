AI is mainly defined in the file "citadel/data/classes/bot_eval.cfg." 

Current AI is driven by an eval() system. That is to say, it has this function called eval() which return an evaluation value to tell how much of an advantage/disadvantage AI is having with the game state. A positive value means AI is advantageous, while a negative value means the opposite. AI will try out different combination of card plays, then "simulate" the game playing until the end of turn, then it will look at the game result and call eval() on it and see how it's doing.

**Current eval functions:**

eval_gamestate=eval_players()+eval_creatures()+eval_lands(),

eval_creatures=sum(eval_creature(ai's creature))-sum(eval_creature(opponent's creature)) and same with the other 2 terms

eval_player=life x15+income x10+max_handsize x5,

eval_land=num(your creature in lane) - num(opponent's creature in lane) - num(opponent's land in lane),

eval_creature=4x life+6x attack+10x fight_outcome(enemy_in_lane)+seal_num*score(distance_to_endzone),

Note: eval_land is a term with tiny value, used mainly to decide the location of a land; whether it's feasible to place the land is to be decided by other factors (Mine by income, Obelisks by eval_creature)

