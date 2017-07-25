**Note:** This simulation work is ongoing and these results should be considered preliminary. Results may be updated or augmented before publication.

Here I present some initial simulation results on the Type I error rate and power of the permutation-based mass univariate statistics implemented by the FMUT. 

These simulations were carried out by randomly selecting from a large set of real EEG noise trials (i.e., EEG epochs with the average subtracted; see [Groppe, Urbach, & Kutas, 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)). For simulations of power, real ERP effects from studies collected in our lab were added to the ERPs formed from randomly selected noise trials. 

Note that power simulations were performed for two large and widely distributed effects (the N400 and P300). Performance of these methods may be different for short-lived and spatially focus effects (see simulations in [Groppe, Urbach, & Kutas, 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)).

First, simulations show that when spatial and temporal assumptions are matched, the permutation-based mass univariate approach has similar or better power than the traditional mean time window and spatial ROI approach. When assumptions are relaxed, the permutation approaches—in particular the cluster mass approach—show only modest decreases in power.

Effect | Time Window | Electrodes | cluster mass 0.05 power | cluster mass 0.01 power | Fmax power | BH power | BY power | BKY Power | mean amplitude parametric power | cluster 0.05 temporal extent | cluster 0.01 temporal extent | Fmax temporal extent | BH temporal extent | BY temporal extent | BKY temporal extent
--- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | ---
N400 | 300 - 500 | centroparietal ROI | 0.82 | 0.7896 | 0.7652 | 0.6806 | 0.4074 | 0.6704 | 0.762977778 | 144 | 103 | 73 | 135 | 102 | 150
N400 | 200 - 600 | full 32 | 0.81 | 0.8156 | 0.6764 | 0.6348 | 0.3002 | 0.6254 | 0.46636 | 186 | 173 | 41 | 185 | 97 | 193
N400 (restricted) | 200 - 600 | full 32 | 0.79 | 0.818 | 0.684 | 0.6104 | 0.2968 | 0.6236 | 0.3022 | 159 | 150 | 39 | 153 | 87 | 156
N400 | 0 - 1000 | full 32 | 0.69 | 0.754 | 0.5688 | 0.4892 | 0.1846 | 0.4854 | 0.15608 | 216 | 188 | 34 | 175 | 81 | 180
P300 | 500 - 750 | centroparietal ROI | 0.394 | 0.3704 | 0.338 | 0.2406 | 0.0996 | 0.2526 | 0.338533333 | 144 | 91 | 45 | 124 | 83 | 139
P300 | 400 - 900 | full 32 | 0.2536 | 0.2728 | 0.2168 | 0.1432 | 0.031 | 0.132 | 0.09592 | 210 | 150 | 29 | 121 | 51 | 120
P300 | 0 - 1000 | full 32 | 0.2212 | 0.2208 | 0.1732 | 0.1022 | 0.0204 | 0.0928 | 0.07172 | 247 | 165 | 24 | 107 | 41 | 126
simulated P1 | 100 - 150 | centroparietal ROI | 0.6364 | 0.8784 | 0.9872 | 0.9422 | 0.8766 | 0.9502 | 0.3037 | 33 | 22 | 18 | 20 | 15 | 21
simulated P1 | 0 - 300 | full 32 | 0.068 | 0.0912 | 0.806 | 0.6972 | 0.4458 | 0.686 | 0.0482 | 122 | 61 | 11 | 13 | 10 | 13
simulated P1 | 0 - 1000 | full 32 | 0.0528 | 0.0644 | 0.7184 | 0.5436 | 0.3054 | 0.5532 | 0.048433333 | 398 | 148 | 11 | 13 | 9 | 14

Second, consistent with previous simulation work (Anderson & Ter Braak, 2003; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014), our results show that the permutation of residuals method maintains the Type I error rate at acceptable levels with realistic ERP data and sample sizes (n=24).

Mult Comp Corr | Time Window | Type I Error Rate
--- | --- | ---
cluster mass | 0 - 300 | 0.054
cluster mass | 500 - 900 | 0.053
Fmax | 0 - 300 | 0.052
Fmax | 500 - 900 | 0.058
 
Adapted from: Fields, E. C. (2017). *Event-related potential and functional MRI studies of emotion and self-relevance* (Doctoral Dissertation). Tufts University, Medford, MA.