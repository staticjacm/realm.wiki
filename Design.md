
# Main Idea

The style and gameplay I am intending for this game is heavily influenced primarily by ROTMG (realm of the mad god), Nuclear Throne, Terraria and Dwarf Fortress. ** Below may contain spoilers **

# Difficulty

All these inspiration games are very difficult. Each has gameplay situations which are unreasonably difficult - it is unreasonable to expect the player will beat them.

I will use a particular psuedo-norm to describe difficulty for a particular gameplay situation: D(S) = 1 - times_won(S))/times_played(S). Obviously this function maps onto [0, 1]. If D(x) < D(y) then y is more difficult than x. If D(x) = 1 then x is perfectly difficult - there is no chance of winning. If D(x) = 0 then x is perfectly non-difficult and it is gauranteed the player will pass the gameplay situation 'x'. It is likely that most gameplay situations have D ~= 0; these are situations like moving across an obstacle free map, or looking through your inventory.

Most gameplay situations x which are "difficult" are, lets say, 0.25 < D(x): the player will pass the situation 75% of the time. An unreasonably difficult situation x is something like 0.5 < D(x). A bottleneck situation is a small situation x surrounded by other situations yi where D(yi) << D(x).

As a player gets more skilled at a game their D-norm for a particular scenario should decrease due to their overall skill, and their experience with that particular scenario.

## Nuclear Throne

The primary inspirational contribution of Nuclear Throne is the idea that things aren't necessarily better or worse, just different. For example, the starter-pistol does less damage than the heavy pistol but it uses less ammo proportionally. Steroids and Eyes are completely different characters but each has a different ~and orthogonal~ advantage compared to the other.

* The game gets successively more difficult the more loops you are in. I kept somewhat detailed statistics of my runs and found that on average there was a roughly D 0.85 difficulty for the start of the game to 0-7-3. The difficulty for the start of the game to 1-1-3 was roughly D 0.95 and by 1-3-3 it increased to D 0.99. It is definitely unreasonable to expect me to succeed in the game past 1-4

### ROTMG

* The ability to back out of situations by teleporting to nexus is a very interesting gameplay mechanic. It enables risk-taking behavior (which is a good thing in videogames) by providing a safe-haven that can be accessed any time with the only problem being the loss of a potentially rewarding immediate situation.

* Some dungeons are exceptionally easy. The Undead Lair, for instance, had a D-norm for me around D 0.005. Whereas the Abyss of Demons had a D-norm around 0.4.

* Some gameplay situations are outright impossible without multiple people playing them simultaneously.

### Terraria

Terraria is a great example of the kitchen-sink theme / style. What I mean by that: everything and anything is valid in the Terraria universe; from magic, to futuristic weapons, to occult hyperbeings, its all allowed. Compare that to Starbound - the (a) spiritual successor to Terraria - nothing except those things that can be described (at least theoretically) by fully predictable elements of physics are possible in the Starbound universe. 

### Dwarf Fort