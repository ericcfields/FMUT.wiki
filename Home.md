# Factorial Mass Univariate ERP Toolbox Documentation

**IMPORTANT NOTE:** This is a beta version of this software. Do not assume the results are accurate without further independent testing. Please report any bugs, problems, issues, or suggestions to  Eric.Fields@tufts.edu.  

**If you use the toolbox to perform analyses or to produce figures used in a publication, please cite it.** We are currently working on a paper explaining and motivating the tests implemented in the FMUT and providing simulation results of their Type I error rate and power. For now, you can cite the software directly:
* Fields, E. C. (2017). Factorial Mass Univariate ERP Toolbox [Computer software]. Available from: https://github.com/ericcfields/FMUT/releases

The FMUT is a work in progress with regular bug fixes and feature additions. To be notified of updates and future releases, please join the [Mass Univariate Toolbox users group](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox#Users_Group).

## Background and general introduction

The Factorial Mass Univariate ERP Toolbox (FMUT) is an extension to David Groppe’s [Mass Univariate ERP Toolbox (MUT)](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox). The MUT implements *t*-tests for several different mass univariate approaches to the analysis of ERP data. The FMUT adds to this by implementing one-way and factorial ANOVA versions of the same mass univariate approaches.

This documentation assumes you are familiar with the mass univariate approach and the various multiple comparisons corrections that can be used. It also assumes you are familiar with the Mass Univariate Toolbox and have some basic familiarity with MATLAB.

For reviews of the motivation, logic, and implementation of mass univariate statistics for ERP data, see:

* Luck, S. J. (2014). [The mass univariate approach and permutation statistics](https://mitpress.mit.edu/sites/default/files/Ch_13_Mass_Univariate_and_Permutations_0.pdf).
* Groppe, D. M., Urbach, T. P., & Kutas, M. (2011). Mass univariate analysis of event-related brain potentials/fields I: A critical tutorial review. *Psychophysiology, 48*(12), 1711-1725.

You will also fine a lot of useful information that goes beyond what it is available here in the [documentation and tutorial for the Mass Univariate Toolbox](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox). I strongly recommend that you read that material if you will be conducting mass univariate analyses and using the FMUT.

### Funding Note

This software was developed in the NeuroCognition of Language Lab at Tufts University. Development was supported by by NIMH (R01 MH071635) and NICHD (R01 HD082527) to Gina Kuperberg.