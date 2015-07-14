![Sequencing data as flows](http://mjsull.github.io/HapFlow/images/intro.png)
**Interpreting HapFlow representations of sequencing data** 

The left images shows sequenced reads aligned to a reference genome, two alleles are present at 3 variant sites. The most common variant at each site is indicated with a red bar and the least common is indicated with a blue bar. HapFlow determines the variant profiles of all reads. It then creates a flow for each unique variant profile. Each flow represents a read or reads with that variant profile. Width of the flow indicates the proportion of reads with the profile. Black vertical lines indicate variants and position of the flow in the Y axis indicates which variant is present at that position in the flow. Direction of the arrow indicates the direction of the reads from which the flow was created.

![Sequencing data from a mixed-strain Chlamydia infection](http://mjsull.github.io/HapFlow/images/hapflow.png)

**HapFlow representation of paired-end Illumina reads from a mixed strain *Chlamydia* infection.**