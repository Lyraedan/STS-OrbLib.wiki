Welcome to the STS-OrbLib wiki!

# Using the new framework
It's very easy to get started using the framework. It consists of essentially a new base class for your orbs.
This base class contains new helper functions to add more functionality to your orbs.

Before you would define your custom orbs like this.

```java
public class OurOrb extends CustomOrb {
...
}
```

With this library you would define them like this.

```java
public class OurOrb extends ExtendedOrb {
...
}
```

And that's it really.

Worry not, ExtendedOrb itself extends CustomOrb so you're functionality will remain the same but now you'll have access to the OrbLib framework.
If you already have a character with Orbs changing it to ExtendedOrb will not break anything.

# Features

## Functionality
* Removing Orbs after x amount of turns (Effectiveness)
* Functionality to evoke all orbs when every orb slot is filled
* Rightclickable Orbs - Can be used for specific toggle effects
* Orb Listener
> The Orb listener lets you make one Orb listen out to the events of another.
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

# Base Game Patches
While OrbLib aims to keep base game patches to a minimum The Defect has been patched so that he uses orbs that use the framework rather then his usual orbs.
Don't worry if your mod uses his base game orbs they still happily exist and function like usual.

The new versions his cards, potions and relics channel are:
* DefectLightningOrb
* DefectFrostOrb
* DefectDarkOrb
* DefectPlasmaOrb

Having it patched like this allows Defects orb channel cards to be compatible with other characters also using OrbLib

# Code Examples
hello world