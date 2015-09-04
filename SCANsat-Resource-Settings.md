### Contents

* [Home][home]

* [Resource Settings][1]
    * [Biome Lock][1a]
    * [Instant Scan][1b]
    * [Requires Narrow Band][1c]
    * [Disable Stock Scanning][1d]


#### [:top:][top] SCANsat Resource Settings
------------------------------------

> ![][settings]

SCANsat provides multiple options for resource scanning that can complement, simplify, or replace stock scanning systems.

There are four primary options:

##### [:top:][top] Resource Biome Lock

When disabled this bypasses the need for surface scanning as described in the stock scanning section; note that this only applies to resource maps and abundance readouts displayed by SCANsat, not through stock modules. By default this is enabled and SCANsat maps and readouts will follow the stock rules for displaying resource abundance.

##### [:top:][top] Instant Resource Scan

By default SCANsat checks to see if a planet has been scanned using the stock orbital survey, if it has then SCANsat automatically fills in all of resource coverage maps; basically this allows you to use SCANsat maps and overlays to display resource concentrations without any additional scanning. 

When disabled all interaction between stock scanning and SCANsat coverage is removed. You can still scan planets and view resource maps using stock mechanisms, but if you want to display resource overlays on SCANsat maps you will need to use SCANsat scanning mechanisms (which follow the same basic rules as described in the scanning section).

##### [:top:][top] Requires Narrow Band Scanner

This option is intended to preserve the need for a second, high-resolution resource scanner, regardless of what the SCANsat settings are.

When enabled several SCANsat maps and functions are affected:
* The info readout display at the bottom of the big map and the tooltips for the SCANsat planetary overlays require that a narrow-band scanner be in orbit, that the orbital inclination is cabable of covering the location in question, and that it is within scanning range to display resource concentrations
* The resource abundance readout in the Instruments Window requires a narrow-band scanner onboard your current vessel to display values
* The zoom map will only show resource overlays if a narrow-band scanner is in an orbit that can cover the location shown in the map, and is within scanning range

When disable none of these restrictions are in place.

##### [:top:][top] Disable Stock Scanning

This is the most far reaching option. When toggled on, the stock functions of the M700 Survey Scanner and the M4435 Narrow-Band Scanner are disabled. This prevents using the stock orbital scan (and subsequently the stock planetary overlays, as long as you haven't already scanned the planet), the narrow-band scanner's high-resolution map, and replaces the resource abundance displays in the right-click context menu of the narrow-band scanner and surface scanning module. The ground truthing function of the surface scanning module is unaffected.


[home]: https://github.com/S-C-A-N/SCANsat/wiki
[top]: #contents
[1]: #top-scansat-resource-settings
[1a]: #top-resource-biome-lock
[1b]: #top-instant-resource-scan
[1c]: #top-requires-narrow-band-scanner
[1d]: #top-disable-stock-scanning
[settings]:  