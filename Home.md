# Factorial Mass Univariate Toolbox Documentation

**IMPORTANT NOTE:** This is a beta version of this software. Do not assume the results are accurate without further independent testing. Please report any bugs, problems, issues, or suggestions to  Eric.Fields@tufts.edu  

**If you use the toolbox to perform analyses or to produce figures used in a publication, please cite it.** We are currently working on a paper explaining and motivating the tests implemented in the FMUT and providing simulation results of their Type I error rate and power. For now, you can cite the software directly:

Fields, E. C. (2017). Factorial Mass Univariate Toolbox [Computer software]. https://github.com/ericcfields/FMUT

## Background and general introduction

The Factorial Mass Univariate (FMUT) is an extension to David Groppe’s [Mass Univariate Toolbox (MUT)](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox). The MUT implements *t*-tests for several different mass univariate approaches to the analysis of ERP data. The FMUT adds to this by implementing one-way and factorial ANOVA versions of the same mass univariate approaches.

This documentation assumes you are familiar with the mass univariate approach and the various multiple comparisons corrections that can be used. It also assumes you are familiar with the Mass Univariate Toolbox and have some basic familiarity with MATLAB.

For reviews of the motivation, logic, and implementation of mass univariate statistics for ERP data, see:

* Luck, S.J. (2014). [The mass univariate approach and permutation statistics](https://mitpress.mit.edu/sites/default/files/Ch_13_Mass_Univariate_and_Permutations_0.pdf).
* Groppe, D. M., Urbach, T. P., & Kutas, M. (2011). Mass univariate analysis of event-related brain potentials/fields I: A critical tutorial review. *Psychophysiology, 48*(12), 1711-1725.

For introduction to the functionality and usage of the Mass Univariate Toolbox, see: 
http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox

The FMUT uses the GND structure of the MUT. FMUT functions also use the same basic syntax and many of the same options as similar MUT functions. Information available in the MUT documentation will not be repeated below, so it is highly recommended you read [the MUT tutorial](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox:_Tutorial) before reading this documentation.

Please contact Eric Fields (Eric.Fields@tufts.edu) with any issues.