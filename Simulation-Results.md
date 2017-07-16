**Note:** This simulation work is ongoing and these results should be considered preliminary. Results may be updated or augmented before publication.

Here I present some initial simulation results on the Type I error rate and power of the permutation-based mass univariate statistics implemented by the FMUT. 

These simulations were carried out by randomly selecting from a large set of real EEG noise trials (i.e., EEG epochs with the average subtracted; see [Groppe, Urbach, & Kutas, 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)). For simulations of power, real ERP effects from studies collected in our lab were added to the ERPs formed from randomly selected noise trials. 

Note that power simulations were performed for two large and widely distributed effects (the N400 and P300). Performance of these methods may be different for short-lived and spatially focus effects (see simulations in [Groppe, Urbach, & Kutas, 2011b](./References-and-Further-Reading#introduction-and-overview-of-mass-univariate-statistics-and-corrections-for-erp-data)).

First, simulations show that when spatial and temporal assumptions are matched, the permutation-based mass univariate approach has similar or better power than the traditional mean time window and spatial ROI approach. When assumptions are relaxed, the permutation approaches—in particular the cluster mass approach—show only modest decreases in power.

Effect | Time Window | Electrodes | cluster mass power | Fmax power | mean amplitude parametric power | cluster temporal extent | Fmax temporal extent
--- | ---| --- | --- | --- | --- | --- | ---
N400 | 300 - 500 | Cz, CP1, CPz, CP2, Pz | 0.82 | 0.77 | 0.76 | 144 | 73
N400 | 200 - 600 | full 32 | 0.81 | 0.68 | 0.45 | 186 | 41
N400 | 0 - 1000 | full 32 | 0.69 | 0.57 | 0.15 | 216 | 34
P300 | 500 - 750 | Cz, CP1, CPz, CP2, Pz | 0.39 | 0.34 | 0.34 | 144 | 45 
P300 | 400 - 900 | full 32 | 0.25 | 0.22 | 0.09 | 210 | 29
P300 | 0 - 1000 | full 32 | 0.22 | 0.17 | 0.08 | 247 | 24

Second, consistent with previous simulation work (Anderson & Ter Braak, 2003; Still & White, 1981; Winkler, Ridgway, Webster, Smith, & Nichols, 2014), our results show that the permutation of residuals method maintains the Type I error rate at acceptable levels with realistic ERP data and sample sizes (n=24).

Mult Comp Corr | Time Window | Type I Error Rate
--- | --- | ---
cluster mass | 0 - 300 | 0.054
cluster mass | 500 - 900 | 0.053
Fmax | 0 - 300 | 0.052
Fmax | 500 - 900 | 0.058
 
Adapted from: Fields, E. C. (2017). *Event-related potential and functional MRI studies of emotion and self-relevance* (Doctoral Dissertation). Tufts University, Medford, MA.