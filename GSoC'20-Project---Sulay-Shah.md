![GSoC Logo](https://camo.githubusercontent.com/ed508e9c66d718f76333215a139af24f8bb8fa8d/68747470733a2f2f6d75736573636f72652e6f72672f73697465732f6d75736573636f72652e6f72672f66696c65732f4361707475726525323064253237652543432538316372616e253230323031362d30332d303125323030392e34382e31315f302e706e67) \
![](https://camo.githubusercontent.com/b4d98dbbf4a5a180c37324cc40e4ae2ae616769e/68747470733a2f2f616268692d626c6f67732e7765622e6170702f696d616765732f67736f6332302f6f7267732e706e67)

| Name | [Sulay Shah](https://github.com/sulays) |
|-|-|
| Organization | Digital Impact Alliance (DIAL) at UN Foundation : [moja global](https://moja.global/) |
| Project | [FLINT agricultural soils module](https://summerofcode.withgoogle.com/projects/#5630168913149952) |
| Mentors | [James Leitch](https://github.com/leitchy) and [Guy Janssen](https://github.com/gmajan)| 

## Links
* [Weekly Blog](https://hub.osc.dial.community/t/moja-global-flint-agricultural-soils-module/1608/23) posted during GSoC.
* [Weekly Standups](https://hub.osc.dial.community/search?q=Weekly%20GSoC%20Standup%20%40sulay15399%20order%3Alatest) posted during GSoC.
* [Code Repository](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model)
   * [Pull Requests](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/pulls?q=is%3Apr+author%3Asulays+) made by me.
   * [Issues](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/issues?q=is%3Aissue+author%3Asulays+) created by me.

## Introduction
FLINT is a modular tool that supports better land management and helps reduce greenhouse gas (GHG) emissions worldwide and allows multiple models and data required to better understand land management to be brought together in one place. This project is for the implementation of new models to monitor land sector GHG emissions and support sustainable land management. There are already several existing models that have been attached, but many more are required to make the system complete. This project involves specifically implementing the agricultural soils model that is used to estimate non-CO2 GHG emissions from agricultural practices.

## Features Implemented
The following events and module were created to simulate the Tier 1: Nitrogen emissions as mentioned in the [IPCC documentation](https://www.ipcc-nggip.iges.or.jp/public/2019rf/pdf/4_Volume4/19R_V4_Ch11_Soils_N2O_CO2.pdf) 
* [Organic and Synthetic fertilizer events](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/wiki/Organic-and-Synthetic-fertilizer-events)
* [Plant and Harvest events](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/wiki/Plant-and-Harvest-Events)
* [Manure Management events](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/wiki/Manure-Management-Event)
* [Land-use Change module](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/wiki/Land-use-Change-module)
* [New Transforms](https://github.com/moja-global/GSoC.FLINT.Module.Agricultural_Soil_Model/wiki/New-Transforms)

## Future Contribution Ideas
* Users might need to simulate the module using a different data structure. This will create inconsistencies when simulating. So, we can create first-timer issues for these data inconsistencies and attract new developers to solve them and understand how FLINT works. 
* Implementing the Tier 2 and Tier 3 modules for Nitrogen emission from agricultural soils.

## Conclusion

This past summer contributing have been immensely fun for me. I've had the opportunity to work along with some insanely kind and supportive people. I'm wholeheartedly grateful to [Guy](https://github.com/gmajan) and [Rob](https://github.com/RobboW) for accepting my proposal and giving me this wonderful opportunity.

It would have been impossible for me to complete this project without the patient and detailed guidance of [Jim](https://github.com/leitchy) and [Rob](https://github.com/RobboW). 

This GSoC is ending but moja global has won a new contributor. I hope it's just the beginning of a long story.








