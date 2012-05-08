* Release Notes v0.1
* * Same 'base' functionnality as MVPlan (v1.5):
* * * buhlmann ZH-L16B
* * * mv-value gradient conservatism (adjustable)
* * * oxygen toxicity (OTU and CNS) calculation
* * * support Open Circuit dives : air, nitrox, trimix, heliox...
* * * support CCR dives with OC deco/bailout if wanted
* * * support dive in altitude
* * * automatic selection of deco when ascending
* * * ...
* * But some differences:
* * * command line only (or direct use in python) : no GUI, no automatic update
* * * only in english
* * * the unit system is only SI:
* * * * meter
* * * * seconds
* * * * bar (almost SI: 1 bar = 10E5 pascal)
* * * * liter (dm3)
* * * Uses 'Tanks' instead of 'Gases' in order to calculate gas consumption for each tank and raise error when dive reach empty tank
* * * All time parameters and calculations are by default in seconds instead of minutes
* * * the END 'Equivalent Narcosis depth' is calculated based on narcosis index of every breathed gases (N2, He and O2) instead of the 'Only N2 is narcotic' in MVPlan
* * * water pressure is by default calculated using the 'real pressure' of water (wich can change between fresh or sea water) instead of '10m == 1bar'