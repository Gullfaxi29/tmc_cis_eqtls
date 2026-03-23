
This repository contains code for the Hewitt lab component (single cell cis-eqtl mapping of P1 TMC cultures) of:

​"​Integrative fine-mapping and single-cell analyses identify novel putative effector genes, cell types, and drug candidates for glaucoma"

The initial data processing (HTMC_count_array.sh, author: Tom Guinan https://github.com/tfguinan) transforms the raw fastq files from the 10X Genomics single cell RNA-seq profiling (Chromium Next GEM Single Cell 3') into clean count matrices + doublet and sampleid assignment using CellRanger Count, Cellbender, Demuxlet etc. through an array job on a PBS cluster.

The downstream analysis pipeline (/conf/*, author: Alex Barnett https://github.com/Gullfaxi29) is impemented though our internal library scAPULA, a collection of wrapper and helper functions for other packages in the python scRNA ecosystem, which allows for the pipeline to be defined declaritively using Hydra/OmegaConfig. The yaml files in /cfg define the operations to build/take the relevant outputs from CellBender, Demuxlet, CellTypist, PEER for the scRNA-seq of our 18 pools, and perform further QC and processing before conducting cis-eQTL mapping using the Memento package (https://github.com/yelabucsf/scrna-parameter-estimation).

/scAPULA/environment.yml defines a conda environment for all scAPULA dependencies (although many included dependencies were used historically/in development and are now superfluous). The scAPULA package itself can be installed from src using pip. The scAPULA library is being continually developed for further/other work and future versions may become incompatible with this existing pipeline.








