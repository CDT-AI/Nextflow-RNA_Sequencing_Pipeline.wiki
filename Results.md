## Results

The results directory provides a structured output of the pipeline, encompassing initial quality checks, trimming, alignment, quantification, and comprehensive QC reporting. Each subdirectory is dedicated to a specific stage of the pipeline, ensuring clarity and organization of the analysis outputs.

- [FASTQC](results/fastqc): FastQC is used for initial quality control checks on raw sequence data.
- [MULTIQC](results/multiqc): MultiQC aggregates and summarizes QC results from multiple tools, including FastQC, into a single comprehensive report.
- [Pipeline Info](results/pipeline_info): This directory contains essential information related to the execution and configuration of the RNA sequencing pipeline.
- [Star Salmon](results/star_salmon): STAR and Salmon are tools used for alignment and quantification of RNA-seq data.
- [Trimgalore](results/trimgalore): Trim Galore is used for trimming low-quality bases and adapter sequences from raw FASTQ files.