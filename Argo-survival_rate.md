# Argo Survival rate (to be improved)

## Survival rate 1:
For each age, we calculate the ratio between the number of deaths that occurred before this age and the total sample of individuals. Operational floats that have not yet reached this age are counted in the numerator. The denominator remains constant along the curve.

**In French:** `Pour chaque âge, et on calcule le rapport entre le nombre de décès survenu avant cet âge et l'échantillon total d'individus. Les flotteurs operationel n'ayant pas encore atteinds cet age sont comptabilisé au numérateur. Le dénominateur reste constant le long de la courbe.`

## Survival rate 2:
For each age, we calculate the ratio between the number of deaths that occurred before this age and the number of operational floats that have reached or exceeded this age. Floats that are alive but have not yet reached this age are not counted in either the numerator or the denominator.

**In French:** `Pour chaque âge, on calcul le rapport entre le nombre de décès survenus avant cet âge, et le nombre de flotteur operational ayant atteint ou dépassé cet âge. Les flotteurs en vie n'ayant pas encore atteinds cet age ne sont comptabilisé ni au numérateur et ni au dénominateur.`

## Survival rate 3:
We focus only on the sub-sample of individuals who are capable of reaching a given age. Then, we calculate the ratio between the number of deaths and survivors among these individuals at that given age. This ratio gives the proportion of deaths among those capable of reaching this age.

**In French:** `On se concentre uniquement sur le sous-échantillon d'individus susceptibles d'atteindre un âge donné. Ensuite, on calcule le rapport entre le nombre de décès et de survivants parmi ces individus pour cet âge donnée. Ce rapport donne la proportion de décès parmi ceux capables d'atteindre cet âge.`