PLEASE USE THE PYTHON VERSION: https://github.com/CLIMADA-project/climada_python

The present MATLAB version of CLIMADA is not supported any more.

####The probabilistic model behind the ECA methodology step 2

 - Hypothetical portfolio containing 1'000 assets (buildings). We assume that the risk assessment tool only contains 12 potential events over a projected period of 200 years. 
 - The hazard module generates the expected intensity (VII) for event no.1 at asset no.1. 
 - The damage function provides us with the mean damage ratio (MDR) for given hazard intensity (4 stands for 4% of the asset's value). Multiplication of MDR and asset value (1'000'000) results in damage (40'000). 
 - Above steps are performed on all 1'000 assets in the portfolio. The sum of all damages produces the total damage from event no.1, i.e. event damage no1. 
 - All above steps are then repeated for the other (11) events in the event set. 
 - Upon completion of all these stages in the modeling process, a list of all event damage is
   produced, upon which damage statistics can be derived (average damage, max damage…).
[[images/natcat_modelling.png]]  
<sup>Source of concept: [Swiss Re, Natural catastrophes and reinsurance](http://media.swissre.com/documents/Nat_Cat_reins_en.pdf)</sup>

<br>
<br>

####Example: Cyclone Sidr (2007) hitting Bangladesh
[[https://github.com/davidnbresch/climada/blob/master/docs/wiki/Sidr_screenshot.png|alt=cyclone Sidr Bangladesh]]
https://vimeo.com/198389316

Modelled with the open source natural catastrophe model ***climada***. ***climada*** (**_clim_**ate **_ada_**ptation). 
Assets coloured green to blue, tropical cyclone windspeed grey to red, resulting simulated damage orange to red. 

####Example: Hurricane Andrew (1992) hitting Southern tip of Florida
[[https://github.com/davidnbresch/climada/blob/master/docs/wiki/Andrew_screenshot.png|alt=hurricane Andrew Florida]]
https://vimeo.com/198387839

Modelled with the open source natural catastrophe model ***climada***. ***climada*** (**_clim_**ate **_ada_**ptation). 
Assets coloured green to blue, tropical cyclone windspeed grey to red, resulting simulated damage orange to red. 

####Example: All major tropical cyclones hitting Southern Florida 1909-2009
[[https://github.com/davidnbresch/climada/blob/master/docs/wiki/TC_Florida_1909_2009.png|alt=tropical cyclones Florida]]
https://vimeo.com/198395009

Over time, the peninsula gets covered with damage (cumulative damage shown). Modelled with the open source natural catastrophe model ***climada***. ***climada*** (**_clim_**ate **_ada_**ptation). 
Assets coloured green to blue, tropical cyclone windspeed grey to red, resulting simulated damage orange to red, resolution 10x10km. Tracks black connected dots. 

####Example: Hurricane Matthew hitting Florida in 2016
[[https://github.com/davidnbresch/climada/blob/master/docs/wiki/TC_Matthew2016_Florida.png|alt=tropical cyclones Florida]]
https://vimeo.com/202068551

####Example: Winter storm Lothar hitting Switzerland in 1999
[[https://github.com/davidnbresch/climada/blob/master/docs/wiki/WS_Lothar_1999_CHE.png|alt=tropical cyclones Florida]]
https://vimeo.com/223292292

<br>
####Next steps 
Read the [introduction](Home) and find out what climada and ECA is.  
Are you ready to start adapting? [Get started!](Getting-started)