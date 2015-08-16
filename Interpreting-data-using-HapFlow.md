![Sequencing data as flows](http://mjsull.github.io/HapFlow/images/intro.png)
**The basics** 

The left images shows sequenced reads aligned to a reference genome - the vertical lines to the right of the reads indicate which flow each read was assigned to. The corresponding "flows" are shown in the right image.

Two alleles are present at each of 3 variant sites. The most common allele at each site is indicated with a red bar and the least common is indicated with a blue bar. HapFlow determines the variant profiles of all reads. It then creates a flow for each unique variant profile. Each flow represents a read or reads with that variant profile. Width of the flow indicates the proportion of reads with the profile. Black vertical lines indicate variants and position of the flow in the Y axis indicates which variant is present at that position in the flow. Direction of the arrow indicates the direction of the reads from which the flow was created.

![Sequencing data as flows 2](https://github.com/mjsull/HapFlow/blob/gh-pages/images/complex_diag.png)

**Paired-end reads**
Similar to the first example, two alleles are present at each of 3 variant sites. The most common allele at each site is indicated with a red bar and the least common is indicated with a blue bar.

An orange rectangle within the blue bar represents the portion of the genome currently being displayed. Underneath, an orange bar with vertical lines represents where the variants are located within the displayed section of the genome, these lines are extended below and spaced an equal distance apart in the area where the flows are viewed.

Each flow consisting of one or more reads is represented as one or more arrows overlapping each variant line that the reads of the flow align to. Width of the arrow represents the number of reads within that flow. Variants on the same read of a pair are joined by a solid line, variants on different reads of a pair are joined by a dotted line. If a a variant is located between two reads in a pair, read pairs are joined by a straight, black, dotted line. These lines can be toggled on and off using the **"Hide gapped"** and **"Show gapped"** commands in the **View** menu.


![Sequencing data from a mixed-strain Chlamydia infection](http://mjsull.github.io/HapFlow/images/hapflow.png)

**HapFlow representation of paired-end Illumina reads from a mixed strain *Chlamydia* infection.**



Arrows grouped at the top of the canvas represent the most common variant, the second group of flows represents the second most common variant and so on. The last group represents potential sequencing, alignment or variant calling errors as they have sequence that has not been called as a variant. Information about the sequence of each variant is represented underneath the flows. The allele in the reference is indicated with an asterix (*).

HapFlow attempts to group flows according to consensus, If a flow is in consensus with shared alleles in a previously defined group, it is assigned that group. Otherwise, it is assigned a new group number. (groups indicated by hue).

Finally flows that start or end **on** the vertical line (not before or after) indicate a flow where the variant falls on the first or last base of the reads in the read. This is done because ends of reads are often  misaligned, in particular when the variant is a variable copy number tandem repeat.