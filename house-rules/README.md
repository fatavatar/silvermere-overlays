# House rules

The Realm of Legends' own limits, on top of MudRev. It adds no content and loads after `mudrev`,
whose races and trainer it changes.

| | |
| --- | --- |
| Races | every race's maximum in all six stats is 100 higher (`races.toml`); the minimums, and so what a point costs, are unchanged |
| Race help | the help page of every race shows the ranges its record has (`help.toml`), which also corrects eight of MudRev's pages |
| Trainer | shop 7110, in the Halls of the Dead (1/7110) and the Black Pit (1/7832), trains to level 255 instead of 220 (`shops.toml`) |

Totals above 250 need a silvermere whose stat form follows the race's maximum: the original's form
takes nothing higher.

```
silvermere overlay check house-rules     # safe while the server runs
silvermere overlay apply house-rules     # stop the server first
```
