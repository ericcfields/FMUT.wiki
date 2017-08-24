# Fully within-subjects designs

Below are sample scripts for fully mass univariate analyses for a within-subjects design. These scripts assume that you have processed your data in EEGLAB and ERPLAB and have ERPLAB .erp files with the averaged ERP for each subject.

The design used in these examples is as follows: You are interested in the effects of semantic priming and corpus frequency on the ERPs elicited by words. Your study uses a 3 (Frequency: low, medium, high) X 2 (Priming: primed, unprimed) design and you want to conduct an ANOVA that will test the two main effects as well as the two-way interaction. 

Within each subject's ERPset, the bins representing the six relevant conditions are as follows:
* Bin1: unprimed low frequency
* Bin2: unprimed medium frequency
* Bin3: unprimed high frequency
* Bin4: primed low frequency
* Bin5: primed medium frequency
* Bin6: primed high frequency

## Making the GND struct

First you need to import your .erp files into a GND struct that will be used for analysis. This script creates a GND and downsamples it from 512Hz to 128Hz.

```matlab
%Make sure all EEGLAB functions are on the MATLAB path
[ALLEEG, EEG, CURRENTSET, ALLCOM] = eeglab;
close all;

%ERP sets to include in GND
subs = {'filepath\sub1.erp', ...
        'filepath\sub2.erp', ...
        'filepath\sub3.erp', ...
        'filepath\sub4.erp', ...
        'filepath\sub5.erp', ...

%Create a GND structure
GND = erplab2GND(subs, ...
                'use_bins', 1:6, ...
                'exclude_chans',{'VEOG','HEOG'}, ...
                'exp_name','FreqPrime', ...
                'out_fname', 'FreqPrime.GND');
 
%Add bins for following up main effects of Frequency
GND = bin_mean(GND, 1, 4, 'Low Frequency'); %bin 7
GND = bin_mean(GND, 2, 5, 'Medium Frequency'); %bin 8
GND = bin_mean(GND, 3, 6, 'High Frequency'); %bin 9

%Downsample the data in the GND from 512Hz to 128 Hz using boxcar filter
%Filter averages together each time point with the surrounding 2 time
%points
GND = decimateGND(GND, 4, 'boxcar', [-200 -1], 'yes', 0);

% Visually examine data
gui_erp(GND, 'exclude_chans', {'centroparietal_cluster'})
```

## Running a mass univariate analysis

COMING SOON

# Designs with a between-subjects factor

Below are example scripts for a mass univariate analysis of a design with a between subjects factor. The within-subjects component of the design is the Frequency X Priming paradigms described above. In this section, we are further concerned with the effects of age in this paradigm, and data has been collected from both young adults and older adults.

## Making the GRP

Analyses with a between-subjects factor use the GRP struct. The GRP struct is created by first creating a GND for each group, and then combining them.

```matlab
%Make sure all EEGLAB functions are on the MATLAB path
[ALLEEG, EEG, CURRENTSET, ALLCOM] = eeglab;
close all;

%% Make young adults GND

%ERP sets to include in GND
subs = {'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\03_EmProb_L1_CB.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\04_EmProb_L5_LC.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\07_EmProb_L3_JR.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\08_EmProb_L10_MS.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\09_EmProb_L11_SM.erp'};

%Create a GND structure
GND_Y = erplab2GND(subs, ...
                'use_bins', 1:6, ...
                'exclude_chans',{'VEOG','HEOG'}, ...
                'exp_name','FreqPrime', ...
                'out_fname', 'FreqPrime_young.GND');
 
%Add bins for following up main effects of Frequency
GND_Y = bin_mean(GND_Y, 1, 4, 'Low Frequency'); %bin 7
GND_Y = bin_mean(GND_Y, 2, 5, 'Medium Frequency'); %bin 8
GND_Y = bin_mean(GND_Y, 3, 6, 'High Frequency'); %bin 9

%Downsample the data in the GND from 512Hz to 128 Hz using boxcar filter
%Filter averages together each time point with the surrounding 2 time
%points
GND_Y = decimateGND(GND_Y, 4, 'boxcar', [-200 -1], 'yes', 0);

% Visually examine data
gui_erp(GND_Y, 'exclude_chans', {'centroparietal_cluster'})


%% Make older adults GND

%ERP sets to include in GND
subs = {'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\03_EmProb_L1_CB.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\04_EmProb_L5_LC.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\07_EmProb_L3_JR.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\08_EmProb_L10_MS.erp', ...
'R:\Public\GK_lab\Eric\EmProb\ERP\DATA\ERP sets\09_EmProb_L11_SM.erp'};

%Create a GND structure
GND_O = erplab2GND(subs, ...
                'use_bins', 1:6, ...
                'exclude_chans',{'VEOG','HEOG'}, ...
                'exp_name','FreqPrime', ...
                'out_fname', 'FreqPrime_old.GND');
 
%Add bins for following up main effects of Frequency
GND_O = bin_mean(GND_O, 1, 4, 'Low Frequency'); %bin 7
GND_O = bin_mean(GND_O, 2, 5, 'Medium Frequency'); %bin 8
GND_O = bin_mean(GND_O, 3, 6, 'High Frequency'); %bin 9

%Downsample the data in the GND from 512Hz to 128 Hz using boxcar filter
%Filter averages together each time point with the surrounding 2 time
%points
GND_O = decimateGND(GND_O, 4, 'boxcar', [-200 -1], 'yes', 0);

% Visually examine data
gui_erp(GND_O, 'exclude_chans', {'centroparietal_cluster'})

%% Make GRP

GRP = GNDs2GRP('gui', 'out_fname', 'FreqPrim.GRP');
```