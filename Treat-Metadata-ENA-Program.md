## Description

The **treat_metadata_ENA** program allows to combine and treat the metadata associated to the fastq files based on the treatment information provided by a Treatment Template file. This program corresponds to the **Optional Programs group**. 

The provided metadata can be treated in three different modes:

* **Merge Mode**. This treatment will merge the metadata with the same sample name (as indicated in the the "sample_name" column of the Treatment Template) generating a unique entry in the resulting Metadata Table. As in the case of the treat_fastqs program this will be done if the combination of fastq types is a permitted configuration. For further details about the permitted configurations see [Treat Fastqs Program Documentation](https://github.com/tbcgit/mtdctk/wiki/Treat-Fastqs-Program). 

* **Rename Mode**. This treatment will merge the metadata with the same sample name (as indicated in the the "sample_name" column of the Treatment Template) generating a unique entry in the resulting Metadata Table. As in the case of the treat_fastqs program this will be done if the combination of fastq types is a permitted configuration. For further details about permitted configurations see [Treat Fastqs Program Documentation](https://github.com/tbcgit/mtdctk/wiki/Treat-Fastqs-Program). 

* **Copy Mode**. This treatment will merge the metadata ignoring the "sample_name" column of the Treatment Template using instead the original sample name of the fastq files as reference for merging metadata. 

The resulting `PROJECT_treated_metadata.tsv` file will have the following structure:

* **Treatment Template derived columns**. The following columns are:
    * `Final Sample Name`. The "final_files_sample_name" column indicates the sample names of the final treated fastq files. 

    * `Original Sample Name`. The "original_files_sample_names" column indicates the sample names of the original fastq files. This names are determined based in a sample name separator (-sep parameter), a sample name separator appearence (-n_sep parameter) and the associated fastq pattern (-p parameter). 

    * `Treatment Sample Name`. The "treatment_sample_name" column indicates the sample name provided in the the "sample_name" column of the Treatment Template.

    * `Treatment Fastq Type`. The "treatment_fastq_type" column indicates the different fastq types(pair1, pair2 or single) associated to the final sample names as represented in the Treatment Template.  

 
* **Metadata Table derived columns**. This will include the merged metadata for the different columns of the Metadata Table. Except for some unnecessary metadata columns that are not included in the final `PROJECT_treated_metadata.tsv` file (nominal_length, read_count, base_count,  fastq_bytes, fastq_md5, fastq_ftp, fastq_aspera, fastq_galaxy, submitted_bytes, submitted_md5, submitted_ftp, submitted_aspera, submitted_galaxy, submitted_format, sra_bytes, sra_md5, sra_ftp, sra_aspera, sra_galaxy, cram_index_ftp, cram_index_aspera, cram_index_galaxy, nominal_sdev, Read depth).

When combining information for a final sample name, if multiple different values are found these will be separated by a semicolon(;). In some cases, the program will ignore this circumstance as they are interpreted as a not problematic expected situation ('sample_accession', 'secondary_sample_accession', 'experiment_accession', 
                                  'run_accession', 'library_name', 'experiment_title', 'experiment_alias', 
                                  'run_alias', 'sample_alias', 'broker_name','sample_title', 'first_public',
                                  'last_updated', 'ENA-FIRST-PUBLIC', 'ENA-LAST-UPDATE', 'first_created')


this program checks if there are metadata columns by final sample names that present multiple values







Warnings(if there is more than 1 value after merging): EXTRA_NO_WARNING_COLUMNS y DEFAULT_ENA_NO_WARNING_COLUMNS

warning_report_4_treated_PROJECT.tsv





**Input Elements:**
| Input | Type | Description |
| --- | --- | --- |
| `PROJECT_treatment_template.tsv`  | `File` |  Final Curated Treatment Template   |
| `/directory/path/input` | `Directory` | Downloaded Fastqs Directory |
| `/directory/path/output` | `Directory` | Treated Fastqs Directory |

**Output Elements:**
| Output | Type | Description |
| --- | --- | --- |
| `sample.fastq.gz` | `Files` | Various Treated Fastq Files |

The resulting fastq files are the ones that will be used in the next workflow steps. To get an idea of what the next step is, check the [workflow's diagram](https://github.com/tbcgit/mtdctk/wiki).

## Arguments

**Usage:**
```
treat_fastqs [-h] -t TREATMENT_TEMPLATE -i INPUT_DIRECTORY -o OUTPUT_DIRECTORY 
             [-p FASTQ_PATTERN] [-r1 R1_PATTERN] [-r2 R2_PATTERN] [-x] [-v]
```
**Options:**

| Parameter | Description |
| --- | --- |
| `-h, --help` | Show help message and exit. |
| `-t, --treatment_template` | Treatment Template [Expected sep=TABS]. Indicate the path to the Treatment Template file. |
| `-i, --input_directory` | Input Directory. Indicate the path to the Input Directory with the Fastq files to treat.|
| `-o, --output_directory` | Output Directory. Indicate the path to the Output Directory to save the resulting files.|
| `-p, --fastq_pattern` | Fastq File Pattern (Optional) [Default:".fastq.gz"]. Indicate the pattern to identify Fastq files. |
| `-r1, --r1_pattern` | R1 File Pattern (Optional) [Default:"_1.fastq.gz"]. Indicate the pattern to identify R1 PAIRED Fastq files. |
| `-r2, --r2_pattern` | R2 File Pattern (Optional) [Default:"_2.fastq.gz"]. Indicate the pattern to identify R2 PAIRED Fastq files. |
| `-x, --plain_text` | Plain Text Mode (Optional). If indicated, it will enable Plain Text mode, and text will appear without colors. |
| `-v, --version` | Show program's version number and exit. |

## Examples

**Commands:**

* Treat Fastqs with colored text stdout: 
```
treat_fastqs -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -i downloads -o treated_files
```
* Treat Fastqs with plain text stdout: 
```
treat_fastqs -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -i downloads -o treated_files --plain_text
```
* Treat Fastqs using "fq.gz" instead of the default "fastq.gz" Fastq Pattern: 
```
treat_fastqs -t treatment_template_filtered_PRJEB10949_merged_metadata_example.tsv -i downloads -o treated_files -p ".fq.gz" -r1 "_1.fq.gz" -r2 "_2.fq.gz"
```