PLEASE USE THE PYTHON VERSION: https://github.com/CLIMADA-project/climada_python

The present MATLAB version of CLIMADA is not supported any more.

_**CLIMADA**_ consists of a core module and a variety of additional modules. 
* The _**climada**_ core module covers tropical cyclones only. 
* The _**climada_additional**_ modules include further natural hazards such as 
  * [advanced tropical cyclones](https://github.com/davidnbresch/climada_module_tc_hazard_advanced), 
  * [storm surge](https://github.com/davidnbresch/climada_module_tc_surge), 
  * [torrential rain](https://github.com/davidnbresch/climada_module_tc_rain), 
  * [earthquake](https://github.com/davidnbresch/climada_module_eq_global) and volcano on a global yet local (1km) resolution, 
  * plus [winter storm in Europe](https://github.com/davidnbresch/climada_module_ws_europe).
  * Other additional modules offer further functionalities such as [creating an global asset exposure layer](https://github.com/davidnbresch/climada_module_GDP_entity) based on GDP and night light data, generating [all hazards for given country](https://github.com/davidnbresch/climada_module_country_risk) and visualizing [results als kml-files](https://github.com/davidnbresch/climada_module_kml_toolbox) in Google Earth. 


 
• Get the *** CLIMADA*** core module from GitHub<sup>1</sup>, i.e. go to https://github.com/davidnbresch/climada
and either click on the *Download ZIP* button or on *Clone in Desktop*.

• Enter *startup* in the MATLAB Command Window and press Enter (or Return). This initializes ***climada***, sets some variables (e.g. the location of the data folder<sup>3</sup>) and detects any ***climada_additional*** modules<sup>4</sup>. 
  
• It is ok if there are no further modules shown, as long as *… done* appears.
  
• Start by invoking the climada demonstration by entering *climada_demo*
in the MATLAB Command Window<sup>5</sup>, which is also the best way to test
whether ***climada*** works properly – play with the sliders.

<br>
[[images/climada_demo_1.png]]
<br>

[[images/climada_demo_2.png]]
<br>

[[images/climada_demo_3.png]]
<br>

[[images/climada_demo_4.png]]


<br>

While the standard _**climada**_ setup contains the data folder within _**climada**_, one can
also create a folder named climada_data parallel to climada to allow for core climada
data NOT being synched (only the folder ../climada/data within core climada gets
synched). This way, any data used in _**climada**_ beyond the default files will not be
synchronised.

In order to grant core _**climada**_ access to additional modules (see
https://github.com/davidnbresch), create a folder *climada_modules* on the same
level as the core climada folder to store any additional modules. This way, ***climada***
sources all modules' code upon startup.

<br>
<br>


####Next steps 
Read the [introduction](Home) and find out what CLIMADA and ECA is.  
Read more on [natural catastrophe modelling](NatCat-modelling).  

<br>
----

<sup>1</sup> About GitHub, [recommended reading (especially chapters 1, 2 and 3)](http://git-scm.com/book/en/v2) and [directly to the pdf](https://progit2.s3.amazonaws.com/en/2015-02-21-5277c/progit-en.346.pdf)

<sup>2</sup> Same procedure in Octave, see also *Notes on Octave* below.

<sup>3</sup> Usually the folder you downloaded or cloned to from GitHub.

<sup>4</sup> The global variable *climada_global* (a struct) contains all these variables. See the code climada_init_vars.m which sets all these variables. Make sure you never issue a *clear all* command, as this would also delete *climada_global* and hence climada would not find it’s stuff any more.

<sup>5</sup> A *climada_additional module* extends the functionality of climada and allows users to further develop climada without risking to change the core code. See further below for some examples of modules.

<sup>6</sup> From now on, just type any command in Courier in the MATAB Command Window, as we will not state this each time again.