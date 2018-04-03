Tool architecture includes the process of:
* identifying [[ITHIM-R modules]], sub-modules and various structural elements
* define their relationships
  * visually ([[Master flow chart]])
  * by describing their inputs, functions, and outputs
  * by defining processed data in detail (codebooks, variables, attributes)
* defining and harmonizing a [[nomenclature]] by which structural elements are referred to. 
* maintaining an [[overview of code files]] and other documents

# ITHIM-R Modules


**Project Modules**:  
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
1. **[[Synthetic "baseline" data]]** 
    1. The process of creating a synthetic sample of 10k individuals, through probabilistic matching of separate input data from  population, travel, and health surveys)
    2. <a name="synthpopdistance"></a> The creation of a baseline vehicle distance dataset based on travel behaviour, occupancy factors, and transport statistics 
    3. <a name="baselinewhw"></a> [The creation of 'Who hit Whom' matrices for baseline](https://github.com/ITHIM/ITHIM-R/wiki/The-creation-of-'Who-hit-Whom'-matrices-for-baseline)
    4. Visualization and Checking of Baseline Data (review and validation of entered data vs. synthetic population produced)
1. **[[Scenario Definition]]** (Creation of Synthetic "Scenario population") (2 options:)    
     1. Manipulation of baseline population through a scenario definition module (interface or code).  
     2. creation of a synthetic "scenario" population, based on local data sources, analogous to steps for baseline population. Further: use case definitions, criteria, methodologica parameters, etc.)
    1. Visualization and Checking of Scenario Population Data
(review and validation of entered data vs. synthetic population produced)
1. **[[Environmental Impacts Calculations]]**
    1. Carbon emissions 
    1. Air pollution background concentration
1. **[[Exposure calculations]] for each scenario (for baseline see 4 above)**
    1. PA (calculation of total METhrs/week or similar)
    1. AP (calculation of long term exposure equivalents, PM2.5,..)
1. **[[Health Impact Calculations (stage 1)]]** This module requires detailed sub-structures based on:   
     1. Population Impact Fraction: PA, AP  
     1. Events Calculation: [Injury event calculation](https://github.com/ITHIM/ITHIM-R/wiki/Injury-Event-Calculation)
1. **[[Health Impact Calculations (stage 2)]]** This module requires detailed sub-structures based on:   
     1. [PIF-PAF applied-directly-to-GBD-data-or-via-PMSLT](https://github.com/ITHIM/ITHIM-R/wiki/Impact-calculation-method:-PIF-applied-directly-to-GBD-data-or-via-PMSLT)
     1. <a name="injurygbd"></a> [Conversion of injury events into disease burdens](https://github.com/ITHIM/ITHIM-R/wiki/Conversion-of-injury-events-into-disease-burdens-(e.g.-%25-life-long)) (e.g. % life long)
     1. Outcome definitions: deaths, dalys, injuries, etc.     
1. **[[Impacts presentations]]**
(outcome definitions, level of detail, visualization)
    1. combined pathway results
    1. pathway specific
1. **Overarching modules**
    1. [[User interface]]
    1. [[Website contents/documentation]]
    1. **[[Tool Parameters]]** ("is the math being done in miles or km?" A central place for default values, units, constants, assumptions to be called by various tool elements)
    1. Comparison approaches 
(Impact calculation methods, CRA, lifetables, etc.)


1. Overarching domains
    1. [[Coding guidelines]]
    1. [[Documentation]]
    1. [[Scientific publications]]
    1. Dissemenination
    1. Case studies/applications

