## Description

The **download_metadata_ENA** program allows downloading the metadata associated with a ENA study project by collecting the information available in the ENA Browser and the data related to the project’s samples using the mg-tooolkit package (https://pypi.org/project/mg-toolkit/). It corresponds to the **Main Programs group**. 

Three files will be generated:
* PROJECT_ENA_browser.tsv
* PROJECT_mg-toolkit.tsv
* PROJECT_ENA_metadata.tsv

The resulting `PROJECT_ENA_metadata.tsv` file is the one that will be used in the next workflow steps. 

## Arguments

**Usage:**

`download_metadata_ENA [-h] -p PROJECT [-o OUTPUT_DIRECTORY] [-x] [-v]`
  
**Options:**

| Parameter | Description |
| --- | --- |
| `-h, --help` | Show help message and exit. |
| `-p, --project` | Project Accession. Indicate ENA Study Accession. |
| `-o, --output_directory` | Output Directory (Optional). Indicate the path to the Output Directory. Output files will be created in the current directory if not indicated. |
| `-x, --plain_text` | Plain Text Mode (Optional). If indicated, it will enable Plain Text mode, and text will appear without colors. |
| `-v, --version` | Show program's version number and exit. |

## Examples

**Commands:**

* Download metadata with colored text:  `download_metadata_ENA -p PRJEB10949`

* Download metadata with plain text:  `download_metadata_ENA -p PRJEB10949 --plain_text`

* Download metadata in the specified directory: `download_metadata_ENA -p PRJEB10949 -o /home/user/Desktop/PRJEB10949`


