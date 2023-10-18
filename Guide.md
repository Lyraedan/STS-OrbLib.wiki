Welcome to the STS-OrbLib wiki!

# Using the new framework
It's very easy to get started using the framework. It consists of essentially a new base class for your orbs.
This base class contains new helper functions to add more functionality to your orbs.

Before you would define your custom orbs like this.

`public class OurOrb extends CustomOrb {
...
}`

With this library you would define them like this.

`public class OurOrb extends ExtendedOrb {
...
}`

And that's it really.

Worry not, ExtendedOrb itself extends CustomOrb so you're functionality will remain the same but now you'll have access to the OrbLib framework.
If you already have a character with Orbs changing it to ExtendedOrb will not break anything.