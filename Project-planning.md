## Overview

Durian (Durio zibethinus) is a Southeast Asian tropical plant known for its spine-covered fruit and sulfury and onion like odor. 
D. zibethinus Musang King cultivar is known for its pungent and bitter varieties compared to other cultivars. In this project we are performing draft genome analysis of durian.

### Goals
The goal of the project is to perform different tasks like genome assembly, RNA assembly, do annotation and to compare the gene expressions of different vegetative parts of durian.

### Type of sample
Sample DNA was extracted from D. zibethinus Musang King durian fruit stalk and Sample for transcriptomic analysis was collected from three Musang King fruit arils, three Monthong fruit arils, and three Puang Manee fruit arils, as well as three vegetative parts (stem, root, and leaf).

### Type of data

| Data    | Tissue      | Stage                                              | Tool     |
| ------- | ----------- | -------------------------------------------------- | ---------|
| WGS     | Fruit stalk | -                                                  | Illumina |
| WGS     | Fruit stalk | -                                                  | PacBio   |
| RNA seq | Fruit aril  | 1, 2, 2.5 month post-anthesis and  post-abscission | Illumina |
| RNA seq | Stem        | 1, 2, 2.5 month post-anthesis and  post-abscission | Illumina |
| RNA seq | root        | 1, 2, 2.5 month post-anthesis and  post-abscission | Illumina |
| RNA seq | leaf        | 1, 2, 2.5 month post-anthesis and  post-abscission | Illumina |


### Work Flow

![](https://github.com/AshwiniJatti/GenomeAnalysis_Paper4/blob/main/work_flow.png)


### Time plan

Approximate time required for the analyses are as shown in the table.


| Process                 | Tool         | Estimated Time | Status     |
|-------------------------|--------------|----------------|------------|
| Pre-processing          | Trimmomatic  | ~              |            | 
| Genome assembly         | Canu         | ~17 hr         |            |
| RNA assembly            | Trinity      | ~5.5 hr        |            |
| Assembly improvement    | Pilon        | ~30 min        |            |
| Assembly masking        | RepeatMasker | ~              |            |
| Aligner                 | BWA          | ~1 hr          |            |
| Mapping                 | STAR         | ~15 min        |            |
| Annotation              | BRAKER       | ~              |            |
| Differential expression | HTseq        | ~              |            |


### Data Management

![](https://github.com/AshwiniJatti/GenomeAnalysis_Paper4/blob/main/data_management.png)






