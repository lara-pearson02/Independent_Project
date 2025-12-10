\# Dose-Response Modelling of Inhaled CFU of Anthrax in Rabbits



\## Overview

This project analyses dose-response data from an inhalation study of anthrax in rabbits, taken from https://doi.org/10.3390/pathogens9060461. The goal is to estimate the mortality response of animals to increasing doses of anthrax (increasing numbers of colony forming units (CFU)) and to generate a dose-response curve, including an estimate of the LD50 (dose that causes 50% mortality).  



---



\## Dataset



\- \*\*File:\*\* `cleaned\_inhalation\_dataset.csv`

\- \*\*Columns:\*\*

&nbsp; - `Animal`: Animal ID

&nbsp; - `Dose\_CFU`: Inhaled dose per animal (CFU)

&nbsp; - `MassMedianAerodynamicDiameter\_um`: Aerosol particle size (µm)

&nbsp; - `Survived`: Survival outcome (1 = survived, 0 = died)

&nbsp; - `TimeToDeath\_days`: Time to death (days; NaN for survivors)

\- The dataset has been cleaned and formatted for analysis from a table in a word document.



---



\## Analysis Steps



The analysis starts by importing Python libraries needed for data manipulation, plotting, and statistical modelling. The cleaned dataset is loaded, and a new column, Died, is created to indicate whether each animal died, which serves as the response variable. The data is then summarized by dose, calculating the number of animals, the number of deaths, and the mortality fraction at each dose, which provides an overview of the experimental results. Because dose-response relationships are typically log-linear, zero doses are replaced with a small value, and all doses are transformed using a base-10 logarithm. A logistic regression model is fitted to the aggregated data to relate mortality fraction to the log-transformed dose. Using the model coefficients, the LD50 (the dose predicted to cause 50% mortality) is estimated. Finally, a dose-response plot is generated, showing the observed mortality for each dose and the fitted logistic curve, providing a visual representation of how mortality increases with increasing dose.





