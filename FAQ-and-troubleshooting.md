## How do I start the mod?
The mod starts by going to the Adventurer's Guild in the second year.
The complete set of requirements are:
- Year 2 or later.
- Not a festival day.
- Is spring or summer.
- In multiplayer you must be the host.


## I still can't trigger the first event in Adventurer's Guild !
- Please check that your Content Patcher and SMAPI versions are up to date.
- Also check that both the content pack and main mod are installed properly and are the same version.

<img width="500" height="100" alt="image" src="https://github.com/user-attachments/assets/ceb40157-9fbf-4869-b0dd-e8c57f20f1f9" />

If you're still having issues feel free to start a post in [NexusMods](https://www.nexusmods.com/stardewvalley/mods/33104?tab=posts) or the [Discord](https://discord.gg/qr2rPWzs6r), share your [log](https://smapi.io/log/) and I'll do what I can to help.


## How do I get elected?
Votes are counted based on popularity. If you have a lot of hearts with many villagers you will probably do alright in the election. It also helps to talk to the villagers about your plans for mayor, give out leaflets and debate with Lewis. If you call Marlon on the phone he will give you a breakdown of your polling data. Details can be found [here](The-campaign#ways-to-win-votes)

## How do I get the gold statue?
Melt down [Lewis' one](Items#gold-mayor-statue) with the furnace and wait a day.

## How does multiplayer work?
If it's a [multiplayer](multiplayer) game then only the host can become mayor. Also most of the events are only seen by the host. This may change in the future. Farmhands can vote however.


## Does this work on mobile?
While I don't test heavily on the mobile version it should work ok.


## Will the cheat menu affect the mod?
Sort of. You can make yourself popular to win the election and that should be ok. The main issues seems to come from skipping days with the cheat menu. The mod assumes the day start and day end events happen so skipping past them can break things.


## If I said no to running for mayor can I still try again?
Yes you can. Marlon will ask you again in a follow-up event the next year at the Adventure Guild.


## How do I check if I'm going to win?
Use any telephone and call ["Polling Data"](The-campaign#checking-the-polls). This will give a full report.

<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/46c610ba-7625-4b56-a675-e702d482e48e" />



## I'm doing "The Mysterious Qi" quest and I don't know where Lewis' fridge is?
If you're the mayor then its in the basement of the Town Hall and is now a mini-fridge. It uses the same action code as the original so it should act the same.

<img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/fe89268f-7b8a-4911-9289-cbd05aa6144a" />



## The Mayor's desk says a meeting is already planned
Only one council meeting can be planned at a time. The default is every Thursday but can be changed with [GMCM](configuration#council-meeting-days-meetingdays)


## How do I resign / reset the mod?
There are two ways:
1. Interact with the old photos on the wall in the Town Hall basement and confirm. The mod resets after sleep.
<img width="150" height="150" alt="image" src="https://github.com/user-attachments/assets/37943f61-83d1-4ceb-92f4-9b40e1730df9" />

2. Using the SMAPI console run one of these commands

- Reset to start of mod
```
MayorModReset
```
- Reset to voting day
```
MayorModReset voting
```
- Reset to start of of being mayor
```
MayorModReset mayor
```

## Why are Council meetings/Budget menu missing?
You need to have seen Lewis' introduction event. This takes place on Monday or Tuesdays after the Town council introduction.

## Can I skip having to collect tax?
Yes you can just use the console commands to add or remove whatever amount you want from the treasury.
```
MayorModTreasury <AMOUNT>
```

## I accepted a council proposal but nothing has changed.
Most council events now cost money to the town so if you haven't collected enough tax money they will become outstanding payments. You can see outstanding payments in the budget menu.

## When is the next release?
You can check out the [github releases](https://github.com/emuengine/StardewValleyMayorMod/releases) page. This contains full and pre-releases. These are releases which are versioned properly and fine to use but not tested as much. Any build that goes to NexusMods will go through a more thorough test run.


## Something else is broken

1. Check the SMAPI console for errors.
2. Upload your log at [smapi.io/log](https://smapi.io/log).
3. [Open an issue on GitHub](https://github.com/emuengine/StardewValleyMayorMod/issues) or [NexusMods bug page](https://www.nexusmods.com/stardewvalley/mods/33104?tab=bugs) and ill do my best to try and help you out.
