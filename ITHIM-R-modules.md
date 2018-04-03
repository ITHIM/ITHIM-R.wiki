# ITHIM-R Modules
 
Below modules define the **ITHIM-R project structure**. They may or may not have equivalents in the tool **interface structure**.  
The first set of modules roughly follows the **tool work flow** (workflow here refers to the main, linear flow from inputs to outputs. Think of it as a highly simplified architecture. Also see [[master flow chart]]).  
At the bottom, **overarching modules** are listed. These affect multiple of the workflow modules.  
The module names will be a key part of **project and tool [[nomenclature]]** (i.e. the bold names will referred to in GitHub projects, GitHub issue labels, Wiki pages, Call topics, etc. 

1. **[[Data Sources]]**
(Everything related to external data, i.e. user input data, generic data used by the tool, and their various formats, implications, metadata)

1. **[[Data Localization]]**
(The process of adjustments, calibration of international, national data to local settings of a specific ITHIM application. This may include spatial scaling, temporal extrapolation, adjustment for population attributes, etc.)

1. **[[Data Harmonization]]**
(The process of conversion or matching of various data formats and  variable definitions of external data to the generic data formats used in ITHIM (e.g. mode categories))

1. **Synthetic Baseline Data** (i.e. individual data, vehicle data, crash data 
    1. The process of creating a synthetic sample of 10k individuals, through probabilistic matching of separate input data from  population, travel, and health surveys)
    2. The creation of a baseline vehicle distance dataset based on travel behaviour, occupancy factors, and transport statistics
    3. [The creation of 'Who hit Whom' matrices for baseline](https://github.com/ITHIM/ITHIM-R/wiki/The-creation-of-'Who-hit-Whom'-matrices-for-baseline)

1. **[[Scenario Definition]]** (Creation of "Synthetic counterfactual data") (2 options:)    
     1. Manipulation of baseline data through a scenario definition module (interface or code).  
     2. Creation of a "synthetic scenario data", based on local data sources, analogous to steps for baseline data. 

1. **[[Environmental Impacts Calculations]]**
    1. Carbon emissions 
    1. Air pollution background concentration (i.e. as affected under scenario conditions)

1. **[[Exposure calculations]] for each scenario (for baseline see 4 above)**
    1. PA (calculation of total METhrs/week or similar)
    1. AP (calculation of long term exposure equivalents, PM2.5,..)

1. a **[[Health Impact Calculations (PA, AP)]]**    
     1. Calculation of Potential Impact Fractions (PIFs)
     1. Application of PIFs to either
        1. GBD-derived rates of various outcomes (YLL, YLD, deaths), or
        1. Proportionate Multi-State Life Table calculations
     

1. b **[[Injury Impact Calculations (Crashes)]]**    
     1. Events Calculation: [Injury event calculation](https://github.com/ITHIM/ITHIM-R/wiki/Injury-Event-Calculation)
     1. [Conversion of injury events into disease burdens](https://github.com/ITHIM/ITHIM-R/wiki/Conversion-of-injury-events-into-disease-burdens-(e.g.-%25-life-long)) (e.g. % life long)
     
1. **[[Impacts presentations]]**
(outcome definitions, level of detail, visualization)
    1. combined pathway results
    1. pathway specific


1. **Overarching modules**
    1. [[User interface]] (including data visualization, explortation and validation features)
    1. [[Website contents/documentation]]
    1. [[Tool Parameters]] ("is the math being done in miles or km?" A central place for default values, units, constants, assumptions to be called by various tool elements)



1. **Overarching project domains**
    1. [[Coding guidelines]]
    1. [[Documentation]]
    1. [[Scientific publications]]
    1. Dissemenination
    1. Case studies/applications
