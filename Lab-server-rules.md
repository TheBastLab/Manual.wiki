# Lab server rules

General Rules
## Running jobs on the lab server(s)
* Indicate estimated resource usage to slack channel of server (e.g. #motoko):
* number of threads
* memory
* runtime

## General organization

* Use tmux (terminal multiplexer) to run your things
* Regulaly check server load with htop
* Stick to the folder and data organization structure (important!)
* SSD is for temporary usage, HDD space for long-term storage
* Compute data on the SSD drives, but store data on the HDD drives
* Sync your (commented) code with github regularly
* Make backups of the most important data regularly
* Write Readme files and comment your code (so other people can follow)!
* If you need new software tell Jens or the bioinformatitian prior to installation

## Folder and data organization
General directories you can use are (just a quick overview):
* Software/ `#this folder has to be on the SSD drive`
* Data/ `#for e.g. raw genomic data and other important data to keep`
* Scratch/ `#this folder is for data currently analysed (for temporary data) (on SSD)`
* Projects/ `#for organization of (half) finished projects`
  * {project_name}/data/ #raw and processed data
  * {project_name}/results/ #analysed data
  * {project_name}/scripts/ #your (custom) scripts
  * {project_name}/final/ #contains all data for publication
  * github/ #contains scripts/ #data for publication

## Software folders
Directory organization within the Software/ folder (all located on SSD):

* QC/ #contains programs for QC of reads and genomes
* Assembly/ #contains programs for genome and transcriptome assembly
  * subfolders may be e.g. polishing/ etc
* Annotation/ # contains programs for genome and transcriptome annotation
* Repeats/ #contains programs to detect and annotate repeats (TEs)
* Aligner/ #contains programs for mapping
* tools/ #utility tools (bbmap etc)
* scripts/ #contains often used (custom) scripts

## SSD folders
These folders are only temporary and the location for computation to speed up the process.

Organization of directories:
* /Scratch/{user_name}/