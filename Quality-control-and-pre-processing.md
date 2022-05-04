## Quality control

FastQC is one of the quality control tool used to do some checks on raw sequence data. Here It was used on illumina data and also on trimmed and untrimmed transcriptome data to see any problems, which should be taken care before doing further analysis. FastQC produces graphs and tables to assess the sequence data.


![](https://github.com/AshwiniJatti/GenomeAnalysis_Paper4/blob/main/Images/Untrimm_FastQC.png)

Figure 1: FastQC report for untrimmed transcriptome data

![](https://github.com/AshwiniJatti/GenomeAnalysis_Paper4/blob/main/Images/trimm_FastQC.png)

Figure 2: FastQC report for trimmed transcriptome data

Since canu operates in three phases: correction, trimming and assembly, I did not used FastQC and trimmomatic tools for PacBio data. The correction phase will improve the accuracy of bases in reads. The trimming phase will trim reads to the portion that appears to be high-quality sequence.


