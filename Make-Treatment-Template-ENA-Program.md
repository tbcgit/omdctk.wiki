## Description

The **make_treatment_template_ENA** program allows to generate a raw treatment file template using the information available in the previously generated metadata table and the downloaded fastq files. The resulting template file must be further curated so that it can be used by the next programs of the workflow treat_fastqs and treat_metadata_ENA. This program corresponds to the **Optinal Programs group**. 

By default, the raw template will have the following structure:

* **Sample Names Column and Candidates**. The first element will be an empty column named "sample_name" followed by various candidate sample columns (run_accession,	sample_title, sample_alias, sample_column, secondary_sample_accession, library_name, sample_accession, run_alias). More candidate columns can be provided using the Extra Sample Columns option (-e parameter). The user will have to manually select a candidate column and copy its content in the "sample_name" column. After that the candidate sample columns can be left as they are or be removed. This final column must be indicated as "sample_name" in the final curated treatment template header. This will be used to define the final name of the files, except in the cases where “copy” treatment mode is used. 

* **Fastq File Name**. The second element will be a ready to use column named "fastq_file_name" which contains a list of the fastq file names of interest(using the provided Metadata Table as reference) in the provided Fastqs Directory. This column must be indicated as "fastq_file_name" in the final curated treatment template header.

* **Fastq Type**. The third element will be a ready to use column named "fastq_type" which contains a list of the fastq types. Valid options are "pair1", "pair2" or "single". This column must be indicated as "fastq_type" in the final curated treatment template header.

* **Treatment**. The fourth element will be an empty column named "treatment" in which the user will have to indicate the treatment for each file. Valid options are "merge", "rename" or "copy". This column must be indicated as "treatment" in the final curated treatment template header.    

For further details check the following [curated treatment template example]().

**Input Elements:**
| Input | Type | Description |
| --- | --- | --- |
| `PROJECT_metadata.tsv` or `links.txt` | `File` | Input File. For ENA Metadata Mode, it will be one of the Metadata Tables generated in the different steps of the workflow by download_metadata_ENA program (`PROJECT_ENA_metadata.tsv`), merge_metadata program (`PROJECT_merged_metadata.tsv`) or filter_metadata program (`PROJECT_filtered_metadata.tsv`). Whereas for LINKS Mode, it will be a TXT file with URLs to download.   |

**Output Elements:**
| Output | Type | Description |
| --- | --- | --- |
| `run_accession.fastq.gz` | `Files` | Various Fastq files from the ENA study project of interest  |
| `errors_report.tsv` | `File` | Errors Report. Only produced if download errors occurred.  |

The resulting fastq files are the ones that will be used in the next workflow steps. To get an idea of what the next step is, check the [workflow's diagram](https://github.com/tbcgit/mtdctk/wiki).

## Arguments

**Usage:**
```
download_fastqs_ENA [-h] -i INPUT_FILE [-m {ENA,LINKS}] 
                    [-c {fastq_ftp,fastq_aspera,fastq_galaxy,submitted_ftp,submitted_aspera,submitted_galaxy}] 
                    [-n MAX_CONN] [-p] [-o OUTPUT_DIRECTORY] [-x] [-v]
```
**Options:**

| Parameter | Description |
| --- | --- |
| `-h, --help` | Show help message and exit. |
| `-i, --input_file` | Input File. Indicate the path to the Input File with the information to download Fastq files. |
| `-m, --mode` | Execution Mode (Optional) [Default:ENA]. Options: 1) ENA Metadata Table File [Expected sep=TABS] or 2) Links TXT File. Permitted options are {ENA,LINKS}.|
| `-c, --ena_download_column` | ENA Download Column (Optional) [Default:fastq_ftp]. Indicate the ENA Metadata Table column with the links to download. This parameter will be skipped if LINKS mode is used. Permitted options are {fastq_ftp, fastq_aspera, fastq_galaxy, submitted_ftp, submitted_aspera, submitted_galaxy}. |
| `-n, --max_conn` | Max Number of Files in Parallel (Optional:Parfive Parameter) [Default:5]. Indicate the max number of files to be downloaded simultaneously in parallel. |
| `-p, --parfive_verbose` | Parfive Verbose (Optional:Parfive Parameter). If indicated it will enable parfive verbose. |
| `-o, --output_directory` | Output Directory (Optional). Indicate the path to the Output Directory. Output files will be created in the current directory if not indicated. |
| `-x, --plain_text` | Plain Text Mode (Optional). If indicated, it will enable Plain Text mode, and text will appear without colors. |
| `-v, --version` | Show program's version number and exit. |

## Examples

**Commands:**

* Download fastqs from Metadata Table with colored text stdout: 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv
```
* Download fastqs from Metadata Table with plain text stdout: 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv --plain_text
```
* Download fastqs from URLs TXT file: 
```
download_fastqs_ENA -i PRJEB10949_error_report_urls.txt -m LINKS
```
* Download fastqs from Metadata Table using "submitted_ftp" instead of the default "fastq_ftp" as ENA Download Column: 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv -c submitted_ftp
```
* Download 10 fastqs simultaneously instead of 5 from Metadata Table : 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv -n 10
```
* Download fastqs from Metadata Table activating Parfive verbose: 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv --parfive_verbose
```
* Download fastqs from Metadata Table in the specified directory: 
```
download_fastqs_ENA -i filtered_PRJEB10949_merged_metadata.tsv -o downloads
```

