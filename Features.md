# Features

## Functionality
* Removing Orbs after x amount of turns (Effectiveness)
* Functionality to evoke all orbs when every orb slot is filled
* Rightclickable Orbs - Can be used for specific toggle effects
* Orb Listener
> The Orb listener lets you make one Orb listen out the the events of another.
> For example you can make OrbA listen out for when OrbB is channelled.

### Orb Listener event types
* CHANNELLED
* EVOKED
* REMOVED
* REMOVED_OR_EVOKED
* RIGHT_CLICKED
> Removed orbs are removed without being evoked. For example, an Orb that has effectiveness that hits its turn limit before being evoked.

## Utility
* Removing Orbs at specific orb indexes
* Evoking Orbs at specific orb indexes
* Calculate Orb damage based on Strength, Weakened, Flight
* Calculate Orb block based on Dexterity, Frail