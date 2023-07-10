## Requirements

This package requires Python3 (**>=3.10**)

## Installation methods

### Installation with Pip

This is the easiest way to install OMD Curation Toolkit. pip is the package manager for the Python Package Manager(PyPI).

```
## Check that python3 version (>=3.10)
python3 --version

## Install package
pip install omdctk==1.0
```

### Installation with Conda env

```
## Create Conda env with python 3.10
conda create --name omdctk python=3.10

##Activate env
conda activate omdctk

## Install package with pip
pip install omdctk==1.0
```

### Installation from source
```
## Clone GitHub repository
git clone https://github.com/tbcgit/omdctk.git

##Enter directory were the pyproject.toml file is located
cd omdctk/src/omdctk

## Check that python3 version (>=3.10)
python3 --version

##Install package locally
pip install .
```

## Test installation

To check that the installation was successful, we will use the [Test omdctk](https://github.com/tbcgit/omdctk/wiki/Test-omdctk-Program) program. This program will test all the programs in the package using the **PRJEB10949** project. Take into account that you need to provide an already existing directory with the Output Directory parameter (-o parameter). This would be the location in which all the resulting files and sub-directories will be generated. Furthermore, the test may take a few minutes depending on your computer and internet connection. 

**Commands**:
```
## Create Example directory
mkdir Example

## Run test
test_omdctk -o Example
```

**Output**:
```
################################################################
##                                                            ##
##    ___  __  __ ___      ___              _   _             ##
##   / _ \|  \/  |   \    / __|  _ _ _ __ _| |_(_)___ _ _     ##
##   |(_)|| |\/| | |) |   |(_| || | '_/ _` |  _| / _ \ ' \    ##
##   \___/|_|  |_|___/    \___\_,_|_| \__,_|\__|_\___/_||_|   ##
##                 _____         _ _   _ _                    ##
##                |_   _|__  ___| | |_(_) |_                  ##
##                  | |/ _ \/ _ \ | / / |  _|                 ##
##                  |_|\___/\___/_|_\_\_|\__|                 ##
##                                                            ##
##   test_omdctk.py                                           ##
##    * v1 - 7 Jul 2023 *                                     ##
##                                                            ##
################################################################

Program Parameters:
┌──────────────────┬─────────┐
│ Argument         │ Value   │
├──────────────────┼─────────┤
│ output_directory │ Example │
│ plain_text       │ False   │
└──────────────────┴─────────┘

This may take a while...

1) Testing download_metadata_ENA.py:

Command:
download_metadata_ENA -p PRJEB10949 -o Example --plain_text

Result: 
Success! All expected files have been generated!

2) Testing merge_metadata.py:

Preparation:
Coping Publication Metadata Table Example in Output Directory

Command:
merge_metadata -e PRJEB10949_ENA_metadata.tsv -ec run_accession -p PRJEB10949_publication_example.tsv -pc run_accessions -o Example --plain_text

Result: 
Success! All expected files have been generated!

3) Testing check_metadata_ENA.py:

Preparation:
Reading package reference output log file

Command:
check_metadata_ENA -t PRJEB10949_merged_metadata.tsv --plain_text

Result: 
Success! The program stdout matches the expected output!

4) Testing filter_metadata.py:

Preparation:
Coping Filter Table Example in Output Directory

Command:
filter_metadata -t PRJEB10949_merged_metadata.tsv -f PRJEB10949_filterfile_example.tsv -o Example --plain_text

Result: 
Success! All expected files have been generated!

5) Testing download_fastqs_ENA.py:

Preparation:
Creating Download Subdirectory

Command:
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv -o Example/downloads --plain_text

Result: 
Success! All expected files have been generated!

6) Testing check_fastqs_ENA.py:

Preparation:
Reading package reference output log file

Command:
check_fastqs_ENA -t filtered_PRJEB10949_merged_metadata.tsv -d Example/downloads --md5_check --plain_text

Result: 
Success! The program stdout matches the expected output!

7) Testing make_treatment_template_ENA.py:

Command:
make_treatment_template_ENA -t filtered_PRJEB10949_merged_metadata.tsv -d Example/downloads --extra_sample_columns sample_column -o Example --plain_text

Result: 
Success! All expected files have been generated!

8) Testing treat_fastqs.py:

Preparation:
Coping Treatment Template Example in Output Directory
Creating Treated Files Subdirectory

Command:
treat_fastqs -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -i Example/downloads -o Example/treated_files --plain_text

Result: 
Success! All expected files have been generated!

9) Testing treat_metadata_ENA.py:

Command:
treat_metadata_ENA -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -m filtered_PRJEB10949_merged_metadata.tsv -o Example --extra_no_warning_columns Run Sample run_accessions run_label --plain_text

Result: 
Success! All expected files have been generated!
```

To see a full and detailed example of dataset curation, see the [Tutorial Full Example](https://github.com/tbcgit/omdctk/wiki/Tutorial-Full-Example) page.