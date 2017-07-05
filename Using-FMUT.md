The FMUT uses the GND structure of the Mass Univariate ERP Toolbox (MUT). FMUT functions also use the same basic syntax and many of the same options as similar MUT functions. 

Information available in the MUT documentation will not be repeated below, so it is highly recommended you read [the MUT tutorial](http://www.openwetware.org/wiki/Mass_Univariate_ERP_Toolbox:_Tutorial) before reading this documentation.

# Performing statistical tests

The FMUT implements one-way and factorial within-subject ANOVAs. Between subjects factors are not currently supported, although there are plans to add them in future versions.

*F*max, cluster mass, and several false discovery rate (FDR) corrections are supported. These are implemented as functions that closely mirror the `tmaxGND`, `clustGND`, and `tfdrGND` functions from the MUT. Most of the options are the same as for those functions, so I will not review them here. The documentation for each function with a full list of options can be seen by typing 
`>> help FUNCTION NAME HERE`
at the MATLAB command line. Below I review how usage of these functions differs from the t-test versions in the MUT.

## Specifying the model

The MUT implements all tests as one-sample t-tests. To test the difference between two conditions, you must first make a difference wave representing the effect you want to test.

For more complex factorial designs, it is often not possible to reduce effects to a single difference wave. The input to FMUT statistical functions is thus somewhat more complicated.

Instead of specifying a single bin, for FMUT functions you must provide the bins for all the conditions in your design. Let’s say you are interested in the effects of priming and corpus frequency on the ERPs elicited by words. Your study uses a 3 (Frequency: low, medium, high) X 2 (Priming: primed, unprimed) design and you want to conduct an ANOVA that will test the two main effects as well as the two-way interaction. In your GND, the bins representing the six relevant conditions are as follows:
* Bin1: unprimed low frequency
* Bin2: unprimed medium frequency
* Bin3: unprimed high frequency
* Bin4: primed low frequency
* Bin5: primed medium frequency
* Bin6: primed high frequency

A cluster mass test of this design can be conducted with the following:

`GND = FclustGND(GND, 'bins', 1:6, 'factor_names', {'Frequency', 'Priming'}, ...`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`'factor_levels', [3, 2])`
  
`'bins', 1:6` specifies that bins 1 through 6 contain the six conditions of the 3 x 2 design. (In MATLAB `1:6` is short hand for the array `[1, 2, 3, 4, 5, 6]`. If you have non-consecutive bins you can specify them via the full array notation.)  
  
For the `'factor_names'` and `'factor_levels'` inputs, the factors are listed in fastest to slowest moving order within the bins specified.  
  
Of course, you will likely want to specify other inputs as well. Take a look at `>>help FclustGND` to see the full set of options.

The other main functions specify the ANOVA model in the same way, but have a different set of other options. See `>>help FmaxGND` and `>>help FfdrGND`.

# Output

The output to file option for FMUT functions is a little different than for MUT functions. Instead of outputting to an ASCII file, FMUT functions output to a spreadsheet. This allows for outputting the full results of factorial ANOVAs in a usable and readable fashion.

When using the `'output_file'` option, you will need to specify the name of a .xlsx file. This spreadsheet will contain the full results including the design and options of the test, cluster statistics and ids, *F*-values, and *p*-values. It should also be formatted for convenient viewing (but see below). 

You may find it easier to view and work with the results in this spreadsheet than in MATLAB. This spreadsheet is also intended be something that can be included as supplementary materials with publications to report full results.

If you would like to produce an output spreadsheet after a test has already been run and stored in the GND variable, you can use the `Ftest2xls` function. 

If you would like to produce an FMUT-style output spreadsheet for *t*-test results from the MUT, you can use the `ttest2xls` function.

### Note for Mac and Linux users
 
Due to limitations with MATLAB’s xlswrite function, FMUT is distributed with a third-party function (`xlwrite`) for writing to spreadsheets on non-Windows system. This function seems to work for basic output purposes, but I haven’t tested it nearly as much as the Windows equivalent. 

One issue with this solution is that the code that applies formatting to spreadsheet output has problems working with `xlwrite` created spreadsheets. As a result, spreadsheets are output without formatting applied by default. Here is a slightly annoying work-around if you want to add the formatting:
1. Create the spreadsheet without formatting (this is the default on non-Windows systems).
2. Open the spreadsheet in Excel and re-save it (this fixes some issues with the way formatting is encoded).
3. Run `format_xls('filepath/your_spreadsheet.xlsx')` at the MATLAB command line.
