## Description

The **test_mtdctk** program allows to test all the programs of the package using the **PRJEB10949** project. This program is especially useful to check that the installation of the package has been successful and to get an example of the files generated during a complete dataset curation process. 

## Arguments

**Usage:**
```
test_mtdctk [-h] -o OUTPUT_DIRECTORY [-x] [-v]
```
**Options:**

| Parameter | Description |
| --- | --- |
| `-h, --help` | Show help message and exit. |
| `-o, --output_directory` | Output Directory. Indicate the path to the Output Directory to save the resulting files. |
| `-x, --plain_text` | Plain Text Mode (Optional). If indicated, it will enable Plain Text mode, and text will appear without colors. |
| `-v, --version` | Show program's version number and exit. |

## Examples

**Commands:**

* Test package programs with colored text stdout: 
```
test_mtdctk -o /home/user/Desktop/Example
```
* Test package programs with plain text stdout: 
```
test_mtdctk -o /home/user/Desktop/Example --plain_text
```
