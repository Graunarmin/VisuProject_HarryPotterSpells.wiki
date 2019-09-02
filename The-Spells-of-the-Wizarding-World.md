# First Steps

### Idea 
##### Using the spells of the Harry Potter Books 
A Visu on when each spell got introduced for the first time, how often they were used in which year, and additional information on what they do and how dangerous they are
- Goal: Find out whether there are more and more advanced and/or dangerous spells used when the characters get older and the story gets darker (e.g. Voldemort's return)


### Dataset
There was no useful dataset, so we created one ourselves:
- collected all the Harry Potter Books as txt files and got a list of all the spells from [here](https://www.pojo.com/harry-potter-spell-list/), which we sortet by hand (we eliminated spells with unknown incantation and all those that do not appear in the books -> knowledge)
- then we used python to 
  - search all the books for all the spells 
  - create a [Dataset](https://github.com/Graunarmin/VisuProject_HarryPotterSpells/blob/master/Spells/Data/used/spells.csv) with the spells as keys, and information on 
    - how often each spell appears in each book 
    - what it does
    - how dangerous it is 
    - it's type
    - it's category 
    - a link to [Pottermore](https://www.pottermore.com/) or the [Harry Potter Wiki](https://harrypotter.fandom.com/wiki/Main_Page) for further reference.
  - create the [spellvisu.html](https://github.com/Graunarmin/VisuProject_HarryPotterSpells/blob/master/Visu/spellvisu.html) 
- after that we started creating a visualization based on this html file in javascript, using [D3](https://d3js.org/)


[comment]: <> (--------------------------------------------------------)


# Creating the Visualization

### The Layout
After several experiments with other forms, we decided on using an [arc diagram](https://github.com/Graunarmin/VisuProject_HarryPotterSpells/wiki/Arc-Diagram), because can depict
- the temporal development of the use of all spells
- the number of uses by the size of the nodes
- which spells are common and which are not
- links between the same spell used in different books

##### The Timeline
- Goes from the first to the seventh book 
- Shows all used spells per book
- Each spell is represented as a node/circle
- The size of each circle indicates how often the spell is used in that book
- The color of each circle represents the spell type
  - Green  = Charm
  - Blue   = Spell
  - Orange = Curse
  - Red    = Unforgivable Curse
- If a spell occurs in more than one book, there are connections between all the occurances


