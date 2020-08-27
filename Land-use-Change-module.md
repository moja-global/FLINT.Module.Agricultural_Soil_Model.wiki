## Introduction - [#18](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pull/18)

Land-use change module is to calculate the emissions N emissions occurring as a result of loss of soil carbon through change in land use or management. It is calculated based on [Equation 11.8](https://www.ipcc-nggip.iges.or.jp/public/2019rf/pdf/4_Volume4/19R_V4_Ch11_Soils_N2O_CO2.pdf#%5B%7B%22num%22%3A46%2C%22gen%22%3A0%7D%2C%7B%22name%22%3A%22XYZ%22%7D%2C68%2C455%2C0%5D) of the IPCC document.

## Configuration

```hjson
{
 "landtype": [ "F", "C", "C", "G", "G", "G"]
},
{
 "landuse": [ "", "Long term cultivated", "Perennial crop", "", "", ""]
},
{
 "management": [ "", "Reduced", "Full", "High intensity grazing", "High intensity grazing", "High intensity grazing"]
},
{
 "input": [ "", "Medium", "Medium", "High", "High", "High"]
},
{
 "change": {
  "transform": {
   "allow_nulls": true,
   "library": "moja.flint.example.agri",
   "type": "CompositeTimeSeriesTransform",
   "data_property": "data_yearly",
   "vars": ["landtype", "landuse", "management", "input"]
  }
 }
}
```
`soil_type`: soil type of the land-unit
## Implementation
`LandUseModule` extracts data from `change` and then calculates the change in soil carbon stock using the data in `Soil_Stock_Change` table.
