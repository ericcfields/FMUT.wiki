## Contents

[**The GND and GRP structures**](./Using-FMUT#the-gnd-and-grp-structures)
  
[**Performing statistical tests**](./Using-FMUT#performing-statistical-tests)
* [Specifying the model](./Using-FMUT#specifying-the-model)
  * [Within-subjects factors](./Using-FMUT#within-subjects-factors)
  * [Between-subjects factors](./Using-FMUT#between-subjects-factors)
* [Options and reccomendations](./Using-FMUT#options-and-recommendations)
* [Output](./Using-FMUT#output)
  * [The F_tests struct](./Using-FMUT#the-f_tests-struct)
  * [Command window output and ploting](./Using-FMUT#command-window-output-and-plotting)
  * [Output to spreadsheet](./Using-FMUT#output-to-spreadsheet) 
* [Pairwise follow-ups](./https://github.com/ericcfields/FMUT/wiki/Using-FMUT#pairwise-follow-ups)
  * [*t*-tests vs. *F*-tests](./Using-FMUT#t-tests-versus-f-tests)
  * [Multiple comparisons correction for pairwise follow-up tests](./Using-FMUT#multiple-comparisons-correction-for-pairwise-follow-up-tests)

# The GND and GRP structures

The FMUT uses the GND and GRP structs from the Mass Univariate Toolbox. These variables store the data for analysis and also store the results of the tests you run.

Instructions for creating a GND and the meaning of the various fields in the GND are described in the [MUT documentation](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox:_creating_GND_variables).

A GRP struct gathers the data from multiple groups, each with their own GND and is created via the `GNDs2GRP` functon. More information is available in the [MUT documentation](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox:_between-subject_t-tests#Creating_a_GRP_variable_from_two_GND_variables).

# Performing statistical tests

The FMUT implements one-way and factorial within-subject ANOVAs. Between subjects factors will be supported in future releases. *F*max, cluster mass, and several false discovery rate (FDR) corrections are supported (see [Mass Univariate Statistics and Corrections](./Mass-Univariate-Statistics-and-Corrections)).

The main functions of FMUT are:
* `FmaxGND`: *F*max test for fully within-subjects designs
* `FmaxGRP`: *F*max test for designs with a between-subjects factor
* `FclustGND`: Cluster mass test for fully within-subjects designs
* `FclustGRP`: Cluster mass test for designs with a between-subjects factor
* `FfdrGND`: FDR corrected mass univariate test for fully within-subjects designs
* `FfdrGRP`: FDR corrected mass univariate test for designs with a between-subjects factor

For more information on these tests see [Mass Univariate Statistics and Corrections](./Mass-univariate-statistics-and-corrections) and [References and Further Reading](./References-and-Further-Reading).

The sections below describe how to specify the ANOVA model and the various options for these tests.

## Specifying the model

The MUT implements all tests as one-sample *t*-tests. To test the difference between two conditions, you must first make a difference wave representing the effect you want to test.

For more complex factorial designs, it is often not possible to reduce effects to a single difference wave. The input to FMUT statistical functions is thus somewhat more complicated.

### Within-subjects factors

Instead of specifying a single bin, for FMUT functions you must provide the bins for all the conditions in your design. Let’s say you are interested in the effects of priming and corpus frequency on the ERPs elicited by words. Your study uses a 3 (Frequency: low, medium, high) X 2 (Priming: primed, unprimed) design and you want to conduct an ANOVA that will test the two main effects as well as the two-way interaction. In your GND, the bins representing the six relevant conditions are as follows:
* Bin1: unprimed low frequency
* Bin2: unprimed medium frequency
* Bin3: unprimed high frequency
* Bin4: primed low frequency
* Bin5: primed medium frequency
* Bin6: primed high frequency

A cluster mass test of this design can be conducted with the following:

`GND = FclustGND(GND, 'bins', 1:6, ...`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'factor_names', {'Frequency', 'Priming'}, ...`    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'factor_levels', [3, 2])`
  
`'bins', 1:6` specifies that bins 1 through 6 contain the six conditions of the 3 x 2 design. (In MATLAB `1:6` is short hand for the array `[1, 2, 3, 4, 5, 6]`. If you have non-consecutive bins you can specify them via the full array notation.)  
  
For the `'factor_names'` and `'factor_levels'` inputs, the factors are listed in fastest to slowest moving order within the bins specified.

### Between subjects factors

Whenever you use `'FmaxGRP`, `FclustGRP`, or `FfdrGRP`, it is assumed that there is a between-subjects factor and this does not have to be explicitly specified. 

FMUT only supports designs with a single between-subjects factor. By default, GRP-based functions will include all groups in your GRP variable as the levels of the between-subjects factor. If you would like to use only a subset of the groups, you can use the `'use_groups'` input.

The name of the between-subjects factors defaults to 'Group'. If you would like to use a different name, you can use the `'bg_factor_name'` input.

As an example, imagine you are conducting the Frequency x Priming paradigm described above and are interested in how these effects differ across age. You have three groups: teens, young adults, and older adults. You want to conduct a test with *only* the young adults and older adults. Here is the code for a cluster mass test of this design:

`GRP = FclustGRP(GRP, 'use_groups', {'young_adults', 'old_adults'}, ...`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'bg_factor_name', 'Age', ...`     
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'bins', 1:6, ...`   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'wg_factor_names', {'Frequency', 'Priming'}, ...`      
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'wg_factor_levels', [3, 2])`  

## Options and recommendations

There are a number of options and choices to be made for each the three main mass univariate approaches. This section describes those options and gives some recommendations where relevant.

TO BE COMPLETED. 

You can see the list of options for each function with a brief description by entering `>>help FUNCTION NAME HERE` at the MATLAB command line.

## Output

### The F_tests struct

The results of every FMUT test you run is stored in the `F_tests` field of your `GND` or `GRP` variable. Here are what the fields of the `F_tests` struct mean.

* **bins:** Bin numbers in the `GND` or `GRP` variable used in the test
* **use_groups:** For designs with a between-subjects factor, the names of the groups used. These names match those found in `GRP.group_desc`
* **group_n:** For designs with a between-subjects factor, the number of subjects in each group
* **factors:** The names of all the factors in the ANOVA design
* **factor_levels:** The number of levels of each factor in the ANOVA design
* **time_wind:** The time window(s) tested
* **used_tpt_ids:** All the sampling points used in the test
* **mean_wind:** Indicates whether the mean_wind option was used. If 'yes', the test was conducted on the mean amplitude across the time window(s) listed above rather than each individual time point
* **include_chans:** Names of all electrodes included in the test
* **used_chan_ids:** Index of all electrodes included in the test
* **mult_comp_method:** The multiple comparison correction used for the test
* **n_perm:** For permutation-based tests, the number of permutations performed to estimate the null distribution
* **desired_alphaORq:** The user specified family-wise alpha or false discovery rate
* **estimated_alpha:** For permutation-based tests, the estimated actual alpha. For approximate tests, no estimated alpha is given
* **seed_state:** The state of the random number generator at the beginning of the test. This allows for exact reproduction of permutation-based tests
* **exact_test:** For permutation-based tests, a 1 indicates and exact tests and a 0 indicates an approximate test for each effect
* **null_test:** An electrode x time point array with 1 for locations where the null was rejected and 0 for locations where it was not for each effect
* **adj_pval:** An electrode x time point array of multiple comparison corrected *p*-values for each effect
* **F_obs:** An electrode x time point array of *F*-observed
* **F_crit:** The *F*-critical value for significance for each effect
* **df:** Degrees of freedom for each effect
* **chan_hood:** For cluster-based tests, an electrode x electrode array specifying which electrodes were considered neighbors for clustering. For example if `GND.F_tests.chan_hood(1,4) == 1`, then channels 1 and 4 were considered neighbors.
* **clust_info:** For cluster-based tests, information on each cluster found: whether it was significant, its *p*-value, the cluster mass statistic, and an id number for each cluster

### Command window output and plotting

By default, a summary of the test and results will be ouput at the MATLAB command window when you run a test. If you would like tests to run quitely, use teh `'verblevel'` input (see above).

If you would like to generate a report of a previously run tests, you can use the `report_results` function.

By default, a raster a plot summarizing the results for each effect will be generated when you run a test. If you do not want to see a raster plot, you can use the `'plot_raster'` function (see above). 

If you would like to generate a raster plot for a previously run test, you can use the `F_sig_raster` function. This function also has a number of options. For example, you can specif the scaling of the plot if you want to make plots across multiple effects with the same scale. See `>>help F_sig_raster` for more information.

### Output to spreadsheet

The output to file option for FMUT functions is a little different than for MUT functions. Instead of outputting to an ASCII file, FMUT functions output to a spreadsheet. This allows for outputting the full results of factorial ANOVAs in a usable and readable fashion.

When using the `'output_file'` option, you will need to specify the name of a .xlsx file. This spreadsheet will contain the full results including the design and options of the test, cluster statistics and ids, *F*-values, and *p*-values. It should also be formatted for convenient viewing (but see below). 

You may find it easier to view and work with the results in this spreadsheet than in MATLAB. This spreadsheet is also intended be something that can be included as supplementary materials with publications to report full results.

If you would like to produce an output spreadsheet after a test has already been run and stored in the GND variable, you can use the `Ftest2xls` function. 

If you would like to produce an FMUT-style output spreadsheet for *t*-test results from the MUT, you can use the `ttest2xls` function.

**Note for Mac and Linux users**
 
Due to limitations with MATLAB’s `xlswrite` function, FMUT is distributed with a third-party function (`xlwrite`) for writing to spreadsheets on non-Windows system. This function seems to work for basic output purposes, but I haven’t tested it nearly as much as the Windows equivalent. 

One issue with this solution is that the code that applies formatting to spreadsheet output has problems working with `xlwrite` created spreadsheets. As a result, spreadsheets are output without formatting applied by default. Here is a slightly annoying work-around if you want to add the formatting:
1. Create the spreadsheet without formatting (this is the default on non-Windows systems).
2. Open the spreadsheet in Excel and re-save it (this fixes some issues with the way formatting is encoded).
3. Run `format_xls('filepath/your_spreadsheet.xlsx')` at the MATLAB command line.

## Pairwise follow-ups

### *t*-tests versus *F*-tests

Let’s say you are comparing the ERPs elicited by neutral, positive, and negative words. You would likely first conduct an ANOVA examining the main effect of emotion. If this effect is significant, you may want to conduct pairwise follow-up tests to examine which conditions differ. For example, it may be that positive and negative words both elicit a larger late positive effect than neutral, but they don’t differ from each other.

Putting aside the question of multiple comparisons across pairwise tests (see below), you would traditionally conduct these pairwise comparisons as *t*-tests. However, you could just as well conduct them as ANOVA. The answer would be the same. For the equivalent ANOVA and *t*-test, *F* = *t*^2 and the *p*-values are identical.

This also holds true for the *t*max/*F*max and FDR approaches. You can conduct pairwise tests using `tmaxGND` or `Fmax GND` and you should get the same answer. Similarly, `tfdrGND` and `FfdrGND` should give you the same answer.

**However, for cluster mass tests, *t*-tests and *F*-tests are not equivalent.** There are two reasons for this.

First, the MUT function `clustGND` forms separate positive and negative clusters. Because *F*-values are squared and always positive, there are only positive clusters for `FclustGND`. If a positive and negative cluster were temporally or spatially adjacent, they would be separate clusters for `clustGND` but one large cluster for `FclustGND`.

Second, as noted above, in the pairwise case, *F*-values are squared *t*-scores. Since the squaring occurs before the scores are summed to form a cluster mass statistic, the values don’t contribute in the same way to *t*-based and *F*-based cluster mass statistics. Consider the two simple clusters below.

Cluster | *t*-scores | *F*-scores | *t* cluster mass | *F* cluster mass
--- | --- | --- | --- | ---
A | 1, 3, 5 | 1, 9, 25 | 9 | 35
B | 1, 1, 6 | 1, 1, 36 | 8 | 38

Cluster A has a larger cluster mass statistic when *t*-scores are used, but cluster B is larger when *F*-scores are used. This is because larger values contribute more to the cluster mass statistic when they are squared. The larger peak value in cluster B leads it to over-take cluster A when the squared *F*-values are used. Thus *F*-based cluster mass statistics are move heavily influence by large values. Given the nature of ERPs, this means they are generally more biased toward the peak of the effect.

Which approach is preferable will likely depend on the nature of the effect you are trying to detect. (Both will have the same Type I error rate, but the *F*-test approach may have greater power for effects with a larger peak. How big the difference is in practice is not clear.) For present purposes, the point is that `clustGND` and `FclustGND` will not give identical answers for the same pairwise comparison.

If you are conducting pairwise tests to follow-up a main effect in an ANOVA, you probably want to test the pairwise contrasts in the same way you tested the original main effect. Otherwise, it may be difficult to interpret the pattern and (spatial and temporal) distribution of the pairwise results in light of the main effect. I would therefore recommend that you use ANOVA (and therefore `FclustGND`) rather than *t*-tests to conduct pairwise follow-ups of main effects when using the cluster mass approach.

### Multiple comparisons correction for pairwise follow-up tests

When multiple pairwise tests are conducted to follow-up an omnibus main effect, a multiple comparisons correction is usually required (although no correction may be required when there are only three levels of the factor and the main effect is significant: see Hayter, 1986, *J Am Stat Assoc*). 

The FMUT does not currently include functionality for applying such multiple comparisons corrections.

However, some common corrections can be applied to directly to *p*-values (e.g., Bonferroni or Dunn-Šidák) and thus are easy for researchers to apply themselves to results from FMUT functions. 

For detailed discussion of follow-up tests and multiple comparisons, see [Kirk (2013), Ch. 5](./References-and-Further-Reading#general-background-on-anova-and-related-issues).

