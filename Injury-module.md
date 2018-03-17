Injuries (fatal, serious, and slight) are modelled as a non-linear function of changes in distance by  'victim mode' and 'striking vehicle'.

Calculation
https://github.com/ITHIM/ITHIM-R/issues/9

Stratification
1) age group (striker/ victim) https://github.com/ITHIM/ITHIM-R/issues/8
2) gender (striker/ victim)
3) mode (striker/ victim)
4) road type
5) injury severity
Events are stratified by road type (motorway, major, minor) if the exposure and event data are available.
Changes in distance are (separately for strikers and victims) summed over age group and gender but not road type.
Road type is most important for regional models, as replacing short trips by walking or cycling will replace distance on local roads rather than motorways. For an urban model this is probably less of a problem.

A major challenge is going between person travel (used for PA and exposure as victims) and vehicle travel 
https://github.com/ITHIM/ITHIM-R/issues/15

