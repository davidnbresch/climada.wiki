####Welcome to the _**climada**_ wiki!

_**climada**_ is the open source natural catastrophe model, that implements the Economics of Climate Adaptation (ECA) methodology, especially steps 2 and 3.

* Probabilistic natural catastrophe damage model,
that also calculates averted damage (benefit) thanks 
to adaptation measures of any kind (from grey to green 
infrastructure, behavioural, etc.).
* _**climada**_ is based on four elements
  * Assets  (i.e. geographical distribution of people, houses, activities, public infrastructure)
  * Damage functions  (relating impact to economic consequence)
  * Hazards  (currently implemented are: tropical cyclones, storm surge, torrential rain, earthquake and volcano on a global yet local (1km) resolution, plus winter storm in Europe)
  * Adaptation measures  (i.e. improved building codes, seawall, sandbags, reefs, mangroves)

* _**climada**_ is running in [MATLAB®](http://www.mathworks.com/products/matlab/), which is a numerical computing environment, and [GNU OCTAVE](https://www.gnu.org/software/octave/), the open source alternative.

<br />
#####The five essential steps of the Economics of Climate Adaptation Methodology
[[images/ECA_steps.png]]
Source (and detailed methodology): ECA Working Group
See  [Shaping climate-resilient development, a framework for decision-making, page 122ff](http://media.swissre.com/documents/rethinking_shaping_climate_resilent_development_en.pdf#page=122)
  
 
<br />    
#####The probabilistic model behind the ECA methodology step 2

 - Hypothetical portfolio containing 1'000 assets (buildings). We assume that the risk assessment tool only contains 12 potential events over a projected period of 200 years. 
 - The hazard module generates the expected intensity (VII) for event no.1 at asset no.1. 
 - The damage function provides us with the mean damage ratio (MDR) for given hazard intensity (4 stands for 4% of the asset's value). Multiplication of MDR and asset value (1'000'000) results in damage (40'000). 
 - Above steps are performed on all 1'000 assets in the portfolio. The sum of all damages produces the total damage from event no.1, i.e. event damage no1. 
 - All above steps are then repeated for the other (11) events in the event set. 
 - Upon completion of all these stages in the modeling process, a list of all event damage is
   produced, upon which damage statistics can be derived (average damage, max damage…).
[[images/natcat_modelling.png]]
Source of concept: [Swiss Re, Natural catastrophes and reinsurance](http://media.swissre.com/documents/Nat_Cat_reins_en.pdf)

