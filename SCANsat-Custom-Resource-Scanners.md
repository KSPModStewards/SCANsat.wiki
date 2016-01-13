### Contents

* [Home][home]

* [SCANsat Resource Config][1]
* [Creating New Resource Definition[2]


#### [:top:][top] SCANsat Resource Config
----------------------------------

Included in the GameData/SCANsat/Resources folder is a file called SCANresource.cfg. This file contains all currently supported resource types.

The config layout is as below:

    SCANSAT_SENSOR
    {
	 name = Ore
	 SCANtype = 256 //2^8
    }

There are only two values required to define a SCANsat resource.
* Name: This field must match the name of a planetary resource created using the stock resource configs (creating such definitions will not be covered here)
* SCANtype: This is SCANsat's internal identifier for the resource. This value must be a power of two (the numbers following the // denote which power of two is used by that resource) and must not be the same as an existing SCANtype

Additionally, there are several SCANtype values reserved for internal use that are not found in this file. All values below 64 and 524288 (2^19) can't be used. Any higher value (up to 2^32) is available.

#### [:top:][top] Creating New Resource Definition
----------------------------------




[home]: https://github.com/S-C-A-N/SCANsat/wiki
[top]: #contents
[1]: #top-scansat-resource-config
[2]: #top-creating-new-resource-definition