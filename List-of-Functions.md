For more information and a full list of features for each function, you can call the function documentation from the MATLAB command line. For example: 
```matlab
>> help FmaxGND
```

# Main analysis functions

Function | Description
------------ | ------------
`FclustGND` | Cluster mass test for fully within-subjects designs.
`FclustGRP` | Cluster mass tests for designs with a between-subjects factor.
`FfdrGND` | FDR corrected mass univariate analysis for fully within-subjects designs.
`FfdrGRP` | FDR corrected mass univariate analysis for designs with a between-subjects factor.
`FmaxGND` | *F*max test for fully within-subjects designs.
`FmaxGRP` | *F*max mass tests for designs with a between-subjects factor.

# Other useful functions

Function | Description
------------ | ------------
`add_poi_path` | Add locations of Apache POI library .jar files to MATLAB's Java class path. This should be run as part of FMUT installation on Mac and Linux systems.
`get_mean_amplitude` | Get the mean amplitude across the time points/electrodes that were significant in a mass univariate test for each bin and subject; useful for follow-up analyses correlating effect with individual differences, for example.
`ttest2xls` | Outputs *t*-test results (e.g., from `tmaxGND` or `clustGND`) to a spreadsheet in the style of FMUT functions.

# Sub-functions

These functions are generally called by one of the main analysis functions, but can sometimes may be useful to call directly.

Function | Description
------------ | ------------
`calc_Fclust` | Sub-function to calculate an effect for cluster mass tests. Called by `FclustGND` and `FclustGRP`.
`calc_Fmax` | Sub-function to calculate an effect for *F*max tests. Called by `FmaxGND` and `FmaxGRP`.
`calc_param_ANOVA` | Sub-function calculating a parametric ANOVA at each time point and electrode with various multiple comparison correction options. Called by `FfdrGND` and `FfdrGRP`.
`estimate_epsilon` | Calculates the epsilon estimate of the violation of sphericity for each time point and electrode.
`Fclust_corr` | Apply the cluster correction given *F*-observed and the permutation *F*-distribution.
`Fmax_corr` | Apply the *F*max correction given *F*-observed and the permutation *F*-distribution.
`F_sig_raster` | An *F*-test version of the MUT `sig_raster` function.
`fmut.py` | Python module for FMUT. Provides a function to format spreadsheet output.
`format_xls` | MATLAB function for applying formatting to FMUT spreadsheet output. Wrapper for fmut.py, py_fmut.exe (Windows), or py_fmut (Mac).
`Ftest2xls` | Output *F*-test results to Excel. Called by all *F*-test functions when the ‘output_file’ option is used.
`get_effects` | Sub-function that figures out all the effects (i.e., interactions and main effects) in a model and their labels based on the factor names.
`get_int_res` | Calculate interaction residuals for approximate tests of interaction effects.
`get_poi_paths` | Return full file paths of Apache POI .jar files
`perm_crANOVA` | Calculate permutation one-way between-subjects ANOVA (*F*-observed and empirical *F*-distribution).
`perm_rbANOVA` | Calculate permutation within-subjects ANOVA (*F*-observed and empirical *F*-distribution).
`perm_spANOVA` | Calculate permutation split plot (both within and between subjects factors) ANOVA (*F*-observed and empirical *F*-distribution). 
`py_addpath` | General purpose function for updating the Python import path from MATLAB.
`reduce_data` | Reduce data to simplest design that can be used to calculate an equivalent *F*-test.
`report_results` | Report *F*-test results at the MATLAB command window.

# PyInstaller packaged Python code

Folder | Description
------------ | ------------
py_fmut_mac | PyInstaller bundled version of fmut.py that will work without a Python interpreter for Mac.
py_fmut_win | PyInstaller bundled version of fmut.py that will work without a Python interpreter for Windows.

# Third party functions and libraries

All third party code and libraries are released under permissive free and open source licenses. Licenses are distributed with FMUT.

Name | Description
------------ | ------------
Apache POI library | Java API for Microsoft Office documents. Called by xlrwite. See [here](https://poi.apache.org/).
`epsGG` | Function for calculating the Greenhouse-Geisser estimate of epsilon. See [here](https://www.mathworks.com/matlabcentral/fileexchange/12839-epsgg).
`xlwrite` | Function for writing to spreadsheets on non-Winows systems. See [here](https://www.mathworks.com/matlabcentral/fileexchange/38591-xlwrite--generate-xls-x--files-without-excel-on-mac-linux-win).
