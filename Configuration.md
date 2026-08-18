The mod is configurable using the [Generic Mod Config Menu](https://www.nexusmods.com/stardewvalley/mods/5098) (GMCM) or by editing 'config.json' in the 'MayorMod' folder which will be created after the first launch.

## Voting options

| Setting | Description | Default Value | Range |
|---|---|---|---|
| ThresholdForVote | How many voting points a villager needs before they'll vote for you. Lower threshold make it easier to win. see [How Voting Works](How-Voting-Works). | 5 | 0–15 | 
| VoterPercentageNeeded | The percentage of all voters in the town you need to win the election. | 50 | 0–100 |
| NumberOfCampaignDays | How many days you have between registering and election day. *Warning* - This one can cause problems especially if you make it shorter because you may miss things. | 14 | 0–100 |

## Council meeting days (MeetingDays)

| Day | Default | Array Index |
|---|---|---|
| Monday | off | 1 |
| Tuesday | off | 2 |
| Wednesday | off | 3 |
| Thursday | on | 4 |
| Friday | off| 5 |
| Saturday | off | 6 |
| Sunday | off | 0 |

These control which days of the week [Council Meetings](Council-Meetings) are held on.

## Example config.json

```json
{
  "ThresholdForVote": 5,
  "VoterPercentageNeeded": 50,
  "NumberOfCampaignDays": 14,
  "MeetingDays": [false, false, false, false, true, false, false]
}
```
