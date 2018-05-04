# Motivation:

TKTKTK

### Scripts Overview TODO

* wrapper script step 1: /script location/   
  calls: 
  * /script call/

# Output TODO:

 * description
    * /output/[bblid]_[datexscanid]

---

from old wiki to edit

NeuroEcPipeline.m is a pipeline for processing EPRIME .txt files as well as .csv files that contain raw ITC, RISK, and LOSS choice data. This function saves two types of outputs: individual .csv files that contain choice data for each subject, and master .csv files for each type of task that contain data analysis for all subjects. The master files, namely 'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv', are deposited in a user-specified directory.

This function takes one argument, dir, which is the name of the directory to be used to deposit the processed files.

The output files 'ITCData.csv', 'RISKData.csv', and 'LOSSData.csv' list 4 different sources of data using the following "version" key:
1. Out of scanner day2 FNDM
2. In scanner FNDM2 (NODRA)
3. GRMPY
4. NEFF
5. PNC

NeuroEcfilenames.txt is a lists of files that contain data that will be processed in this pipeline. There is code that is commented out in the function that is be used to search for DAY2, FNDM, and GRMPY subject data on monstrum and create the file NeuroEcfilenames.txt, which would then be loaded and processed by the pipeline. In addition, .csv files containing unprocessed choice data for NEFF and PNC subjects are pulled from /import/monstrum2/Users/finkelm/ITC/mack/NeuroEcRawCsvs/ and their paths are added to NeuroEcfilenames.txt.

While the pipeline is running, the percentage of total subjects that have been processed so far is listed and updated on the command line.

The pipeline generates takes EPRIME .txt files and generates .csv files containing choice data that are then saved in individual subjects' folders. The .csvs of choice data from individual NEFF subjects are saved in their respective folders on monstrum, and as there are no PNC subject data folders, the choice data from those subjects are saved in "*specifiedOutputDirectory*/subjects/".

Function directory:
* /import/monstrum/Users/finkelm/ITC/mack/

Example usage:
* NeuroEcPipeline(dir)

Input:
* outputdir (name of directory in which data will be deposited)

Loads:
* NeuroEcfilenames.txt (list of file names, can be created by function also)

Calls:
* eprimetxttomatlab.m (converts emprime .txt file to cell array containing variables)
* getIDs.m (gets scanid and bblid from eprime file)
* getEprimeDate (gets date of scan from eprime file)
* getcsvdata.m (retrieves numerical data 
* getcsvheader.m (retrieves variable names of a .csv file)
* getEprimeDate.m (retrieves date from eprime .txt file)
* ITCanalysis.m (processes ITC data)
* KableLab_RISK_EU (processes RISK data)
* LossAnalysis (processes LOSS data)
* logisticGLMFitAug16.m (processes all data)
* getStructVars.m (recursively retrieves variables contained within structures)
* strsplit.m (splits a string along a delimiter)

Outputs:
* Subject choice data in individual subject's folder (.csv)
* * .csv location for versions 1 and 2: same directory as eprime file
* * location for version NEFF data: /import/monstrum/neff/subjects/bblid_scanid/behavioral/
* * location for PNC data = (dir)/subjects/bblid_scanid/behavioral/
* All imported and processed data (.csv in directory dir)