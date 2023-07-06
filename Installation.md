## Requirements

Python3 (>=3.10)

## Installation methods

### Installation with Pip

This is the easiest way to install MTD Curation Toolkit. pip is the package manager for the Python Package Manager(PyPI).

```
pip install mtdctk==1.0
```

### Installation with Conda env

```
## Create Conda env with python 3.10
conda create --name mtdctk python=3.10

## Install MTD Curation Toolkit with pip
pip install mtdctk==1.0
```

### Installation from source
```
## Clone GitHub repository
git clone https://github.com/tbcgit/mtdctk.git

##Enter directory
cd mtdctk/src/mtdctk

##Install package locally
pip install .
```

## Test installation

To check that the installation was successful, we will use the [Test mtdctk](https://github.com/tbcgit/mtdctk/wiki/Test-mtdctk-Program) program. This program will test all the programs in the package using the **PRJEB10949** project.

**Command**:
```
test_mtdctk -o /home/user/Desktop/Example
```

**Output**:
```
################################################################
##                                                            ##
##    __  __ _____ ___     ___              _   _             ##
##   |  \/  |_   _|   \   / __|  _ _ _ __ _| |_(_)___ _ _     ##
##   | |\/| | | | | |) |  |(_| || | '_/ _` |  _| / _ \ ' \    ##
##   |_|  |_| |_| |___/   \___\_,_|_| \__,_|\__|_\___/_||_|   ##
##                 _____         _ _   _ _                    ##
##                |_   _|__  ___| | |_(_) |_                  ##
##                  | |/ _ \/ _ \ | / / |  _|                 ##
##                  |_|\___/\___/_|_\_\_|\__|                 ##
##                                                            ##
##   test.py                                                  ##
##    * v1 - 29 Jun 2023 *                                    ##
##                                                            ##
################################################################

Program Parameters:
┌──────────────────┬─────────┐
│ Argument         │ Value   │
├──────────────────┼─────────┤
│ output_directory │ prueba/ │
│ plain_text       │ False   │
└──────────────────┴─────────┘

1) Testing download_metadata_ENA.py:

Command:
download_metadata_ENA -p PRJEB10949 -o prueba/ --plain_text

This may take a while...

Result: 
Success! All expected files have been generated!

2) Testing merge_metadata.py:

Preparation:
Coping Publication Metadata Table Example in Output Directory

Command:
merge_metadata -e PRJEB10949_ENA_metadata.tsv -ec run_accession -p PRJEB10949_publication_example.tsv -pc run_accessions -o prueba/ --plain_text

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
filter_metadata -t PRJEB10949_merged_metadata.tsv -f PRJEB10949_filterfile_example.tsv -o prueba/ --plain_text

Result: 
Success! All expected files have been generated!

5) Testing download_fastqs_ENA.py:

Preparation:
Creating Download Subdirectory

Command:
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv -o prueba/downloads --plain_text

Result: 
Success! All expected files have been generated!

6) Testing check_fastqs_ENA.py:

Preparation:
Reading package reference output log file

Command:
check_fastqs_ENA -t filtered_PRJEB10949_merged_metadata.tsv -d prueba/downloads --md5_check --plain_text

Result: 
Success! The program stdout matches the expected output!

7) Testing make_treatment_template_ENA.py:

Command:
make_treatment_template_ENA -t filtered_PRJEB10949_merged_metadata.tsv -d prueba/downloads --extra_sample_columns sample_column -o prueba/ --plain_text

Result: 
Success! All expected files have been generated!

8) Testing treat_fastqs.py:

Preparation:
Coping Treatment Template Example in Output Directory
Creating Treated Files Subdirectory

Command:
treat_fastqs -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -i prueba/downloads -o prueba/treated_files --plain_text

Result: 
Success! All expected files have been generated!

9) Testing treat_metadata_ENA.py:

Command:
treat_metadata_ENA -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -m filtered_PRJEB10949_merged_metadata.tsv -o prueba/ --extra_no_warning_columns Run Sample run_accessions run_label --plain_text

Result: 
Success! All expected files have been generated!
```
