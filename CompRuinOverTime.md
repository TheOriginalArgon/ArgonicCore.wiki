# CompRuinOverTime
This comp inherits directly from vanilla `CompRottable` and is a tweak on it that allows an item to ruin over time without it being affected by temperature.

This comp is used, for example, in the Tribal Medicine 2.0 teas to have them ruin after a certain amount of time, but also preventing the player to be able to conserve them forever by freezing them.

To make use of this code, simply add the following piece of xml inside the `<comps>` tag in your custom `Def`
```xml
<li Class="ArgonicCore.Comps.CompProperties_RuinOverTime">
    <daysToRotStart>0.25</daysToRotStart> <!-- 1/4 day, 6 hours -->
    <rotDestroys>true</rotDestroys> <!-- setting to false is not implemented, might give weird results -->
</li>
```