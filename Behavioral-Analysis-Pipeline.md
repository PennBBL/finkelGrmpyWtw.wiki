# Motivation:

This pipeline allows all GRMPY behavioral data from ITC, Risk Aversion, Loss Aversion, and Willingness to Wait tasks to be processed in a streamlined manner.

# ITC, Loss, Risk Task Processing

## Scripts Overview

NeuroEcPipeline.m processes ITC, RISK, and LOSS behavioral task data.

*  /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/neuroecScripts/NeuroEcPipeline.m
   * requires (in /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/neuroecScripts/):
      * choiceCSVwrite.m
      * getEprimeDate.m
      * ITCanalysis.m
      * itemOrderRisk.mat
      * NeuroEcfilenames.txt
      * getIDs.m
      * KableLab_RISK_EU.m
      * eprimetxttomatlab.m 
      * getStructVars.m
      * ITCDataImporter.m
      * logisticGLMFitAug16.m
      * RiskDataImporter.m
      * getcsvdata.m
      * ITCScreenAnalysis.m
      * strsplit.m
      * getcsvheader.m
      * importedNeuroecData.mat
      * itemOrderITC.mat
      * LossAnalysis.m

## Output

* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/
  * ITCFinkelYYYYMMDD.csv
  * RISKFinkelYYYYMMDD.csv
  * LOSSFinkelYYYYMMDD.csv

The above files refer to spreadsheets that contain processed data across all subjects. YYYYMMDD refers to the date on which the pipeline was run.

* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/itc
  * ITC_processed_BBLID_SCANID_YYYYMMDD.csv
* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/risk
  * RISK_processed_BBLID_SCANID_YYYYMMDD.csv
* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/loss
  * LOSS_processed_BBLID_SCANID_YYYYMMDD.csv

The above files refer to spreadsheets that contain individual subjects' choice data for each trial of each task. YYYYMMDD refers to the date of scan.

## Instructions

NeuroEcPipeline.m is a matlab function that must be called using `NeuroEcPipeline(today)` verbatim within matlab. `today` is a necessary input so that the output .csv files contain the date at which the data was processed. This script was most recently run on 20180508 on MATLAB R2017a.

## Steps

1. Create list of EPRIME text files to be processed. Note: the pipeline can also process DAY2, FNDM2 EPRIME text files, as well as NEFF and PNC csv files, as long as their filenames include the study name (DAY2/FNDM2/etc) and, for EPRIME text files, the task name (ITC/Loss/Risk).


`!ls -d /data/jux/BBL/studies/grmpy/rawNeuroec/*/*/*ITC*.txt > NeuroEcfilenames.txt`

`!ls -d /data/jux/BBL/studies/grmpy/rawNeuroec/*/*/*Loss*.txt >> NeuroEcfilenames.txt`

`!ls -d /data/jux/BBL/studies/grmpy/rawNeuroec/*/*/*Risk*.txt >> NeuroEcfilenames.txt`

2. Process text files based on task and study.
3. Save individual choice data.
4. Save combined subject data.

# Willingness to Wait Processing

anGrp_nodra.m processing raw willingness to wait data.

*  /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/anGrp_nodra.m
   * requires (in /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/):
      * txtOutputProcesser.R
   * requires (in /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/subFx_analysis/):
      * ciplot.m
      * plotByGrp.m
      * qtask_kmSurvival.m
      * runningWtw.m
      * runStatTests.m
      * ssPlot.m
      * createIndivPlots.m
      * plotGroupSC.m
      * qtask_plotKm.m
      * runningWtw_plot.m
      * smartJitter.m
      * txtOutput.m
   * requires (in /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/subFx_load/):
      * loadData_nodra.m


## Output

* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/
  * ITCFinkelYYYYMMDD.csv
  * RISKFinkelYYYYMMDD.csv
  * LOSSFinkelYYYYMMDD.csv

The above files refer to spreadsheets that contain processed data across all subjects. YYYYMMDD refers to the date on which the pipeline was run.

* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/txt_output/qtask_nodra/
  * A pair of .mat and .txt files for each variable containing that variable's values for every subject.
* Found in: /data/jux/BBL/projects/finkelGrmpyWtw/processedData/
  * WTWFinkelYYYYMMDD.csv

WTWFinkelYYYYMMDD.csv contains the combination of all processed variables.

## Instructions

anGrp_nodra.m is a matlab function that must be called using `anGrp_nodra` verbatim within matlab. This script was most recently run on 20180508 on MATLAB R2017a.

## Steps

1. Create list of text files to be processed (this is done in /data/jux/BBL/projects/finkelGrmpyWtw/finkelGrmpyWtwScripts/wtwScripts/subFx_load/loadData_nodra.m).

`!ls /data/jux/BBL/studies/grmpy/rawNeuroec/*/*/*qtask.mat > wtwFilenames.txt`

2. Process text files.
3. Save text output.
4. Process text output, save combined result.