# Description
A computational simulation script in Python to model multi-stage radioactive decay chains 
$\left(_{}^{47}Ca \rightarrow _{}^{47}Sc \rightarrow _{}^{47}Ti \right)$
and evaluate system sensitivity to variations in isotopic half-lives.

# Instructions
* Install numpy
* Install matplotlib
* run python decay_kinetics_simulation.py

# Purpose
Written for an introductory nuclear engineering course at Idaho State University. The results are checked by confirming that the total number of atoms stays constant.

# Results
Population of each nuclide over 10 half-lives of Ca-47:

![Populations of Ca-47, Sc-47, and Ti-47 over time](population.svg)

Sensitivity test with the Sc-47 half-life made 10 times longer (about 3.3 to 33.5 days). Sc-47 builds up because it decays more slowly than Ca-47 feeds it:

![Populations with a longer Sc-47 half-life](sensitivity.svg)
