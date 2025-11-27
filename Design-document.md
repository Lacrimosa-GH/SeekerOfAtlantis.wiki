[Atlantis.txt](https://github.com/user-attachments/files/23789417/Atlantis.txt)

Atlantis

# Combat section

## Ranks 
Each character is in a rank that effects what actions may be available to them. A character will be in the three spaces on the left ->  [.3.2.1 - 1.2.3.]. A character might only be able to reach opponents in the 1st and 2nd rank, while others may only attack the 2nd and 3rd 
Air ranks: Above every rank there is a air rank. Creature occupying the air will be a rank above 

## Turn-based 
Each Creature in combat has a turn. On a turn a character can do a single “action”. When they are done, whoever is next in the “Turn order” may take their action and so on. When everyone has taken a turn, the next Round starts and everyone has 1 more turn.

# Statistics for creatures


## Initiative
Decides the “Turn-order” A dice is rolled. Each creature gets this assigned as their initiative. When the dice is rolled the creature's speed stat is added to the result, meaning that some characters will go first more often if their speed is high.

## Speed. A variable for a creature type. For both challenges and player characters. Is added to the initiative at the beginning when establishing turn order.

## Hitpoints 
each creature has x amount of hitpoints that both decrease and increase during the combat phase, while never passing the max health value of the creature. When it reaches 0 the character has died

### Maxhealth  
the max amount of health a creature can have.

## Mind 
The mind decides the ability (chance of success, accuracy, dmg, etc.) for each character to use magic, but also how sane they are. Some attacks damage the sanity of a player which is set by their mind. The max value of mind is the max value of sanity. Mind value is expended when casting magic.
Max Sanity 
is the maximum value  a character can have. Their Insanity is measured by sanity - maxsanity. 

## Insanity  
A variable containing an int. Each crewmember has their individual value.

## Sanity 
only the player's characters have sanity. If their sanity is reduced to a zero, a random table is rolled. On the table are consequences for the character's mind being pushed to its limit. The result can be good and bad. 
Accuracy
How accurate a character is, opposes the dodge stat ranges from 0-99 for most characters. When attack is made, the dodge of the opponent is subtracted and 

## A basic creature will have -
20 hp : 20 mind : 20 sanity : 20 loyalty : speed 1 : 10 doge : 100 accuracy : Defense 0 : 1-10 Damage

## Actions
Attack: to see if an attack hits take the accuracy - opponents dodge and the resulting number is the percentage chance of hitting.

Buff : depending on x character multiples a specific stat with x multiplier for x rounds and adds the result into the value of that stat. Example : 1.25 * 100 (acc) = 125 accuracy

Defend: Block attacks for an allied creature. (Dmg * prot/100)-dmg yields the actual damage the defender takes when attacked.

Heal: Multiplies the current hp of the character with an x value that varies within range 10%-25%

Move: between the ranks, if moving to a space already occupied, the creature in the occupied space moves to the now unoccupied space and makes room for the creature doing the move action.

## When a character dies
they are added to a “graveyard” list with the name of the character displayed. They will disappear from the ranks and the remaining characters will be moved forward in ranks

# Ship Management section
Outside of combat, manage the ships crew and resources to stay afloat until you find atlantis

The ui is controlled using the mouse to hover over ui elements that

##Roster 
 A roster ui element is on the left side of the screen. All available crewmembers will be shown here. Click and drag them into the party slots to bring them onto the next course of action

###Party slots
The party fits 3 characters. Each slot represents a rank, starting from the left rank 3, 2 then 1.

##Course of action 
 Every shipscene to move on, a choice must be made to where to go. Different islands offer different rewards and resources, some choices will lower the ship loyalty value for following loyalty check. The course of action is a menu on the right side with a list of islands the ship can sail to. 

##Loyalty 
 A value that decides the likelihood of a mutiny to happen. Whenever the course is set to a new island, a check is rolled. The loyalty value is the added value of all the crewmembers individual loyalty

##Insanity and loyalty 
Insanity is the opposing force to the ship's loyalty, The insanity being Max sanity - current sanity. Whenever a “Course of action” is decided, a check to see if the crewmembers will stay loyal happens. The loyalty is measured, if insanity > Loyalty, a mutiny happens and the ship joins the eldritch nightmare, otherwise the crew follows their captain.

### Mutiny 
if a mutiny happens when the crew goes insane and the game is lost. ship sanity > ship loyalty = Mutiny

### Ship insanity 
the added value of all crewmembers sanity - current sanity

Challenge creatures
Zombie
Attacks from rank 1
0 dodge and 



Tables
Sanity Table

Attack random friendly creature including self
5o% health replenished
Pass turns spontaneously
Attack buff (Deal 25% more damage)
Flee combat
Suicide
Switch teams





