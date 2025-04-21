Buttons:
- Update Tanks
- Announce
- Options

Navigation:
- Prev/Next buttons
- Dropdown menu for sections

Header rows
Content rows

![Main](images/Main.png)
# Buttons
There's some buttons at the top of the main view. They are used to navigate between sections, update tanks and announce the current section.

## Update Tanks
The update tanks button tries to update oRA2 tank table. 

## Announce
The announce buttons announces the current section to the raid. It will use the raid warning for warnings and section titles (unless costum channel is set) and use /ra for the other messages.

Clicking announce here would result in the following message:

![Announce](images/Announce.png)
```
[RW] [Cozzalisa]: Raid Assignments: Welcome
[RL] [Cozzalisa]: [Star] Big nasty boss Tank: Cozzalisa Heal: Kaydaawg DPS: Kroken
[RL] [Cozzalisa]: [Skull] Add Tank: Druids Heal: Hunters DPS: Mages
[RL] [Cozzalisa]: [Cross] Add Tank: Paladins Heal: Rogues DPS: Priests
[RL] [Cozzalisa]: [Moon] Add Tank: Shamans Heal: Warriors DPS: Warlocks
[RW] [Cozzalisa]: Warning text will be announced along with assignments into raidchat.
```

As you can see it's using colors for the icons. Some item links are supported as well (defined in Constants.lua)

### Announce single footer
The footer elements (Warnings/Notes, !/? respectively) can be announced by clicking them.  they will always use the raid chat (raid warning when applicable for warnings).

# Data

## Columns
The text for Icon is always hidden in the header and that column gets very little space as it only houses a single texture. Target gets much more space than the rest of the columns, player characters can only have so long names while target can be really long (Grand Widow Faerlina, I'm looking at you).

Players will be colored according to their class and they will have a class icon preceding their name. If the player is missing from the group a ø icon will be used instead. If a player is offline their name will be in red.

## Content rows
A highlight will be present if your name, your class or your group is in the row to make it easier to find assignments relevant to you.