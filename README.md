# 1.3.8-Craps-CSA

**The Blueprint:**
How do you play Craps?
1.First all players roll 2 six-sided dice and whoever rolls the highest number will become "The Roller", if there are any ties they you would roll to determine a single roller.
2.Then the roller sets a bet amount which all players must match together. 
3.he roller rolls again, called the "come out" roll, aiming for either a 7 or 11, while the other players try to roll a 2,3, or a 12. If the first player, roller or not, doesn't roll a 2,3,7,11,12 then the new number they rolled is known as the point number. 
4. Now, if the roller rolls the point number before rolling a 7, he wins the pot, which basically doubles the initial bet
5. If the roller rolls a 7 before rolling the point number, then the crowd splits the dealers money. 

When does a player win? There are two possible ways someone wins

The roller wins if roll is a 7 or 11.
The crowd wins if roll is a 2, 3, or 12.
If neither happens, a point gets set and the game keeps going

The roller wins if he hits the point again before a 7, if a 7 shows up first the roller loses and the crowd splits the pot.

What code components are necessary to build the game? We are required to build the game include conditionals including if and else statements. We used the random module (randint(1, 6) for each die) so the rolls are actually random. A while loop is also used for the point part since we don't know how many rolls it'll take to win

other things we need are:
Variables to keep track of the bet, the pot, the point number, and who the roller is
input() so players can enter their bet
Comparison operators for checking rolls
Logical operators to combine conditions
A class like roll_dice() so we aren't rewriting the same code over and over

Where does DeMorgan's law apply to the logic? DeMorgan's law says not (A or B) is the same as (not A) and (not B). It shows up in two main spots.

First, the point phase loop. The game should keep rolling as long as the roller hasn't hit the point and hasn't hit a 7:

while not (roll == point or roll == 7):

which by DeMorgan's is the same as:

while roll != point and roll != 7:

Second, A point only gets set when the come out roll isn't any of the win/loss numbers

if not (roll == 2 or roll == 3 or roll == 7 or roll == 11 or roll == 12):

is the same thing as:

if roll != 2 and roll != 3 and roll != 7 and roll != 11 and roll != 12:


Create a truth table based on the game logic. This is for the point phase. P = the roller rolled the point, S = the roller rolled a 7

P	S	(P or S)	(not (P or S))	((not P) and (not S))	What happens
F	F	F	T	T	Roll again
F	T	T	F	F	Crowd wins
T	F	T	F	F	Roller wins
T	T	T	F	F	Can't happen

