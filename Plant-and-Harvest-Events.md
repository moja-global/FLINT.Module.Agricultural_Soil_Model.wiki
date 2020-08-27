## Introduction - [#13](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/13), [#21](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/21)

Plant and Harvest events are implemented to calculate the N emissions from crop residues. Based on the [Equation 11.6](https://www.ipcc-nggip.iges.or.jp/public/2019rf/pdf/4_Volume4/19R_V4_Ch11_Soils_N2O_CO2.pdf#%5B%7B%22num%22%3A41%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C529%2C0%5D) of the IPCC document. Plant event plants a plant and then till the occurrence of Harvest event, the plant grows and its yield increases uniformly. Once the Harvest event occurs, the crop residue is transferred to the `debris` pool from the `soil` pool. From the `debris` pool emissions occur to the `atmosphere` pool by exponential decay of the crop residues.

## Configuration

```hjson
// Plant Event
{
 "date": {
   "$date": "2002/03/01"                  // Date at which crop is planted
 },
 "id": 3,
 "type": "agri.PlantEvent",
 "name": "Winter Wheat"                   // Type of crop
},
// Harvest Event
{
 "date": {
   "$date": "2002/07/01"                  // Date at which crop is harvested
 },
 "id": 3,
 "type": "agri.HarvestEvent",
 "name": "Harvest Event",
 "frac_burnt": 0,
 "frac_renew": 0,
 "frac_remove": 0
}
```
* `F_CR table` includes all the variables needed for calculation of emissions.

## Implementation
* 3 variables `planted` (crop is planted or not), `harvested` (crop is harvested or not), `yield` (yield from crop)
* On the occurrence of the Plant event, the `crop_type` is set as the crop type from the configuration.
* On the occurrence of the Harvest event, the `yield` is shifted from the `soil` to `debris` pool.
* An error will occur when Harvest event occurs before Plant event or when a second Plant event occurs before the harvesting of the first crop. 
* On each TimeStep, if the `planted = 0` then the yield is increased uniformly based on the `Growth_Rate` mentioned in the `F_CR table`. If `harvested = 0`, then there will be emissions from the `debris` pool to the `atmosphere` based on the `Decay_Rate` in the `F_CR table`.