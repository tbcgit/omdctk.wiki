## Description

The **Check Fastqs ENA** program enables to carry out some checks of interest on the downloaded fastq files. This program corresponds to the **Control Check Programs group**, <u>which means that it will not generate output files, but rather only information through the command terminal (stdout)<u>.

The analyses are divided into two main parts:

* **Main Information**. Some relevant default information will be displayed: (1) Number of run accessions, (2) Number of unique sample accessions, (3) Number of unique sample aliases, (4) Appearances per library layout, (5) Number of URLs expected to be downloaded, (6) Number of fastq files in the provided directory.

* **Fastq Checks**. Some relevant checks will be carried out for the fastq files: (1) Check that the expected files from the Metadata Table exist in the provided directory, (2) Check if there are fastq files in the provided directory absent in the Metadata Table, (3) Check if there are fastq files of the provided directory with multiple matches in the Metadata Table. Furthermore, it has an optional mode (parameter -m) for checking that the MD5 sum checks of the downloaded files match with the corresponding MD5s in the Metadata Table.

If warnings are detected during the various checks, advice messages will be displayed indicating what could be the reasons for concern and what should be done. 

**Input Elements:**
| Input | Type | Description |
| --- | --- | --- |
| `PROJECT_metadata.tsv`  | `File` | Metadata Table. One of the Metadata Tables generated in the different steps of the workflow by **Download Metadata ENA** program (`PROJECT_ENA_metadata.tsv`), **Merge Metadata** program (`PROJECT_merged_metadata.tsv`) or **Filter Metadata** program (`PROJECT_filtered_metadata.tsv`)|
| `/directory/path/`  | `Directory` | Downloaded Fastqs Directory|

**Output Elements:**
| Output | Type | Description |
| --- | --- | --- |
| `Analysis and Checks` | `stdout` | Results of the different analyses and checks of the Downloaded Fastq Files  |

## Arguments

**Usage:**
```
check_fastqs_ENA [-h] -t METADATA_TABLE -d FASTQS_DIRECTORY 
                 [-c {fastq_ftp,fastq_aspera,fastq_galaxy,submitted_ftp,submitted_aspera,submitted_galaxy}] 
                 [-p FASTQ_PATTERN] [-m] [-x] [-v]
```

**Options:**

| Parameter | Description |
| --- | --- |
| `-h, --help` | Show help message and exit. |
| `-t, --metadata_table` | Metadata Table [Expected sep=TABS]. Indicate the path to the Metadata Table file. |
| `-d, --fastqs_directory` | Fastqs Directory. Indicate the path to the Fastqs Directory. |
| `-c, --ena_download_column` | ENA Download Column (Optional) [Default:fastq_ftp]. Indicate the ENA Metadata Table column that was used to download Fastq files. Permitted options are {fastq_ftp, fastq_aspera, fastq_galaxy, submitted_ftp, submitted_aspera, submitted_galaxy}.  |
| `-p, --fastq_pattern` | Fastq File Pattern (Optional) [Default:".fastq.gz"]. Indicate the pattern to identify Fastq files. |
| `-m, --md5_check` | MD5 Check (Optional). If indicated, it will enable MD5 Check mode. |
| `-x, --plain_text` | Plain Text Mode (Optional). If indicated, it will enable Plain Text mode, and text will appear without colors. |
| `-v, --version` | Show program's version number and exit. |

## Examples

**Commands:**

* Check fastqs with colored text stdout: 
```
check_fastqs_ENA -t PRJEB10949_ENA_metadata.tsv -d downloads
```
* Check fastqs with plain text stdout: 
```
check_fastqs_ENA -t PRJEB10949_ENA_metadata.tsv -d downloads --plain_text
```
* Check fastqs using  "submitted_ftp" instead of the default "fastq_ftp" as ENA Download Column: 
```
check_fastqs_ENA -t PRJEB10949_ENA_metadata.tsv -d downloads -c submitted_ftp
```
* Check fastqs using additional MD5 Check mode: 
```
check_fastqs_ENA -t PRJEB10949_ENA_metadata.tsv -d downloads --md5_check 
```
* Check fastqs using  "fq.gz" instead of the default "fastq.gz" Fastq Pattern: 
```
check_fastqs_ENA -t PROJECT_metadata_files_other_fastq_extension.tsv -d downloads -p ".fq.gz"
```

To see a full and detailed example of dataset curation, see the [Tutorial Full Example](https://github.com/tbcgit/omdctk/wiki/Tutorial-Full-Example) page.
