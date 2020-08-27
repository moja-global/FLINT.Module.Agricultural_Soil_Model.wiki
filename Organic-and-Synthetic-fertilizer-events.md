## Introduction - [#3](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/3), [#8](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/8), [#10](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/10), [#12](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/12)

Organic and Synthetic fertilizer events are implemented based on [Equation 11.1](https://www.ipcc-nggip.iges.or.jp/public/2019rf/pdf/4_Volume4/19R_V4_Ch11_Soils_N2O_CO2.pdf#%5B%7B%22num%22%3A29%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C623%2C0%5D) of the IPCC document. 

## Configuration

- The configuration file contains the `EF_1` variable structure based on [Table 11.1](https://www.ipcc-nggip.iges.or.jp/public/2019rf/pdf/4_Volume4/19R_V4_Ch11_Soils_N2O_CO2.pdf#%5B%7B%22num%22%3A37%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C743%2C0%5D) of the IPCC document. The emission factor has 4 values depending on the weather and type of fertilizer:
1. Wet Climate
2. Dry Climate
3. Wet Climate and Synthetic fertilizer
4. Default (if climate data is not available)
- For the point example, the events are mentioned inside the `eventqueue` variable under `events` with the following example template:
```hjson
{
  "date": {
    "$date": "2000/01/01"                          //Includes the date at which fertilizer is applied
  },
  "id": 1, (eventId)
  "type": "agri.NFertEvent",                       //Type of event. agri.NFertEvent for synthetic and organic events
  "name": "Synthetic fertilizer",                  //Type of fertilizer: 1) Synthetic fertlizer, 2) Organic fertilizer
  "quantity": 100,                                 //Quantity of fertilizer applied (kgN)
  "runtime": 5                                     //Days over which emissions occur
}
```
- For the spatial example, the `eventqueue` variable is kept empty and events are built for each land-unit using the `BuildLandUnitModule`

## Implementation
- Based on the runtime of the event, an `EmissionEvent` is created for each of the days and the total emission is uniformly distributed over the runtime. `EmissionEvent` is created when the `PreTimingSequence` occurs because once the simulation (`TimingInit`) has begun FLINT is looping over the `eventqueue` and adding more events into the `eventqueue` will result in a runtime error. 
- The operation of emission occurs from `soil` pool to `atmosphere` pool.