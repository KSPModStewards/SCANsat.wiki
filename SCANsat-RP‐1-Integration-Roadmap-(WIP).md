This page is a WIP where we can hash out ideas for how to upgrade SCANsat to better fit with more realistic progression such as RP-1 while still retaining stock-friendly behaviour. Please feel free to add suggestions or message me on Discord to discuss.

## Scan Method
I would like to move away from the current 'low res / high res' method in favour of one that is a bit more flexible. My current proposal is to define a 'sensor resolution' and 'FOV' for a scanner, then use those properties and the distance of the scanner to work out the scan resolution. With this method, a high FOV narrows the scanner angle, but allows for focusing all of its sensor resolution into a smaller area, thereby making it work at higher altitudes. A high resolution camera would also then transition to giving lower and lower resolution images the further you were away from the surface, giving a gradual taper instead of a hard cutoff.

Higher sensor resolutions would allow for cameras to either be further away, or scan the surface with a wider FOV. This means that scanning small bodies like Deimos are no longer borderline impossible with the minimum scan distances, and you can always get higher resolution scans by getting closer to the body. Think of the challenge scanning Jupiter or something, where you can get high resolution scans with lower tech, but you need to achieve a low circular orbit, vs upgrading the tech and being able to image it from much further away.

This system makes tailoring sensors to a mission easier, as you can always decrease FOV to allow more distant scans. This would ideally require the parts to increase in size though (like larger camera lenses) that make the system heavier and more bulky. Increases to sensor resolution will always help too, by increasing this. If you're only doing a fly-by, then two cameras would be better: one with a high FOV to see as much of the planet as you can, and one with a low FOV for the most detail during close approach and capturing details of either side of the planet.

## Scanning Modes

Currently, SCANsat uses a 360 x 180 array of 16-bit integers to store data about scan progress. This corresponds to each pixel on the coverage map covering 1° latitude and 1° longitude. Each of the bits in the integer currently correspond to:

### Current Scanning Mode Bits

* Bit 0 - Altimetry Lo-Res
* Bit 1 - Altimetry Hi-Res
* Bit 2 - Visual Lo-Res
* Bit 3 - Biome
* Bit 4 - Anomaly Position
* Bit 5 - Anomaly Detail (info + preview)
* Bit 6 - Visual Hi-Res
* Bit 7 - Resource Lo-Res
* Bit 8 - Resource Hi-Res

This does mean that, in the existing setup, there are unused bits that could potentially be used to expand the capability of this system.

## Concept Scanning Mode Bits

#### Bit 15 - Detail Mode
In the current system, regions can only be scanned in 1° intervals regardless of body size. This is fine for stock, but when expanding this out to Real Solar System scale, this corresponds to a ~100x100km square! By using this bit as a flag, we could then use the remaining 15 bits in the integer (32,768 values) to point to another array that expands this out (ex. point to a 100x100 pixel square to give 0.01° accuracy). Lots of partial scans across a planet with detail mode on would greatly increase file size though, hence wanting to keep this as a flag that could be disabled if not needed. Filling the expanded region with all of the same scan type would also turn off the detail flag, so 100% scans with this feature turned on wouldn't bloat save size at all.

Main use case I see for this are low altitude scans, where it doesn't make sense for photos taken flying on Earth would cover 100km². This would allow for higher resolution edges to scanned regions that better map to the conditions.


#### Bit 14 - Cloud Cover
Some planets are permanently covered in cloud (Venus and Titan spring to mind), but the current SCANsat visual scan just punches straight through them! Setting this bit would pull visual data from the cloud textures instead of the surface textures, properly obscuring visuals of the surface. This could be bypassed with an altitude config (ie. scan a planet from below XX km and you are below the clouds), giving a fun use for planes and balloons dipping below the clouds before you can see the surface. Altimetry would not be affected, so landing / flying sites could still be chosen by terrain details. Additionally, sensors could be configured to scan in 'cloud ignoring mode' and just show the surface properly anyway. As for Mars global dust storms and such? Maybe have a time component that changes the config, or just accept that it's not perfect. TBD.


#### Bits 12-13 - Anomalies
Same as the current method, but moved around for better grouping.


#### Bit 11 - Unused
Unused - keep for future upgrade potential.


#### Bits 8-10 - Resources
Allow for resource LOD modes (give 8 codes for better resolution / precision output). Potentially have multiple resource modes (water, metals, gases, etc) if that would be used. Not sure about this one. If this isn't needed, then Bits 8-9 will function as current and Bit 10 will go unused.


#### Bit 7 - Biome
Unlike the current SCANsat method, I would like biome data to inherit its resolution from a combination of altimetry and visual data. Basically, if there is both altimetry and visual data for a region, the biome should be shown. Biome border mapping should also follow the lower bound of the scan resolution (no more perfect boundaries to biomes without perfect scans!), so having good visual and altimetry scans are important to maximise science when choosing a landing site. Current thoughts are that Black and White visual scans should drop the biome resolution by 1, since colour will make it easier to pick out details and such.

This bit will likely be set internally only, but will exist to bypass this system and show perfect biome data as before. Without setting this, it will be emergent from your other scans. Maybe also set for bodies such as gas giants, where there is no altimetry data and so it shouldn't require it for biome finding.


#### Bits 4-6 - Altimetry Data
By allocating multiple bits to the altimetry data scans, it is possible to assign multiple LODs for scan resolution. If playing with Mirage, my original thought was to use the LOD bits as filters, so the maximum LOD sampled for maps would correspond 1:1 with that (so LOD 0 is a 256x256 cubemap, and each LOD above this doubles your resolution, up to LOD 7 which would just be unlimited). This allows for repeated upgrades to scanning technology, always doubling the available resolution of your altimetry data.


#### Bits 0-3 - Visual Data
By allocating mulitple bits to the Visual Data scans, we are able to assign a lot more levels of detail for scan resolution. Current thoughts are:
* Bit 3 - Colour Bit
* Bit 0-2 - LOD

If playing with Mirage, my original thought was to use the LOD bits as filters, so the maximum LOD sampled for maps would correspond 1:1 with that (so LOD 0 is a 256x256 cubemap, and each LOD above this doubles your resolution, up to LOD 7 which would just be unlimited). The colour bit would be mainly used for RP-1, as black and white cameras predated colour ones and some of the scans would be done at a higher resolution in black and white. As it stands, the colour bit would just set colour and keep the existing scan resolution, but I think that's tolerable for the purposes of a mod.


## Downsides
These would be major refactors that would break existing maps and likely completely change the parts for this mod, and will take a lot of work to sort out the behind the scenes processing for this.