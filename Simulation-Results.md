**Note:** This simulation work is ongoing and these results should be considered preliminary. Results may be updated or augmented before publication.

Here I present some initial simulation results on the Type I error rate and power of the permutation-based mass univariate statistics implemented by the FMUT. 

These simulations were carried out by randomly selecting from a large set of real EEG noise trials (i.e., EEG epochs with the average subtracted; see [Groppe, Urbach, & Kutas, 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)). For simulations of power, real ERP effects from studies collected in our lab were added to the ERPs formed from randomly selected noise trials. 

First, simulations show that when spatial and temporal assumptions are matched, the permutation-based mass univariate approach has similar or better power than the traditional mean time window and spatial ROI approach. When assumptions are relaxed, the permutation approaches show only modest decreases in power. For widely distributed effects, the cluster mass test shows the best power properties, while the *F*max test has the best power for focal effects.

Effect | Time Window | Electrodes | cluster mass 0.05 power | cluster mass 0.01 power | Fmax power | BH power | BY power | BKY Power | mean amplitude parametric power | cluster 0.05 temporal extent | cluster 0.01 temporal extent | Fmax temporal extent | BH temporal extent | BY temporal extent | BKY temporal extent
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
N400 | 300 - 500 | Cz, CP1, CPz, CP2, Pz | 0.82 | 0.79 | 0.79 | 0.68 | 0.41 | 0.67 | 0.76 | 144 | 103 | 73 | 135 | 102 | 150
N400 | 200 - 600 | full 32 | 0.81 | 0.82 | 0.68 | 0.63 | 0.30 | 0.63 | 0.47 | 186 | 173 | 41 | 185 | 97 | 193
N400 | 0 - 1000 | full 32 | 0.69 | 0.75 | 0.57 | 0.49 | 0.18 | 0.49 | 0.16 | 216 | 188 | 34 | 175 | 81 | 180
P300 | 500 - 750 | Cz, CP1, CPz, CP2, Pz | 0.39 | 0.37 | 0.34 | 0.24 | 0.10 | 0.25 | 0.34 | 144 | 91 | 45 | 124 | 83 | 139
P300 | 400 - 900 | full 32 | 0.25 | 0.27 | 0.22 | 0.14 | 0.03 | 0.13 | 0.10 | 210 | 150 | 29 | 121 | 51 | 120
P300 | 0 - 1000 | full 32 | 0.22 | 0.22 | 0.17 | 0.10 | 0.02 | 0.09 | 0.07 | 247 | 165 | 24 | 107 | 41 | 126
simulated P1 | 100 - 150 | Cz, CP1, CPz, CP2, Pz | 0.64 | 0.88 | 0.99 | 0.94 | 0.88 | 0.95 | 0.30 | 33 | 22 | 18 | 20 | 15 | 21
simulated P1 | 0 - 300 | full 32 | 0.07 | 0.09 | 0.81 | 0.70 | 0.45 | 0.69 | 0.05 | 122 | 61 | 11 | 13 | 10 | 13
simulated P1 | 0 - 1000 | full 32 | 0.05 | 0.06 | 0.72 | 0.54 | 0.31 | 0.55 | 0.05 | 398 | 148 | 11 | 13 | 9 | 14

Second, consistent with previous simulation work (Anderson & Ter Braak, 2003; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014), our results show that the permutation of residuals method maintains the Type I error rate at acceptable levels with realistic ERP data and sample sizes (n=24).

Mult Comp Corr | Time Window | Type I Error Rate
--- | --- | ---
cluster mass | 0 - 300 | 0.054
cluster mass | 500 - 900 | 0.053
Fmax | 0 - 300 | 0.052
Fmax | 500 - 900 | 0.058
  
  
This work will be presented at the Cognitive Neuroscience Society meeting in March:  
Fields, E. C. & Kuperberg, G. R. (2018). [*Having your cake and eating it too: Flexibility and power with mass univariate statistics for ERP data*](https://www.cogneurosociety.org/mycns/?page=poster_detail&id=1849). Poster to be presented at the 25th Annual Meeting of the Cognitive Neuroscience Society, Boston, MA.