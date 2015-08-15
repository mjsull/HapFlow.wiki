The flow format consists of one of each of these lines

**'C \<chromosome_name>'**

chromosome_name - the name of the chromosome reads are aligned to

**'I \<max_var> \<depth_count_median> \<depth_count>'**

max_var – maximum variations found at a single site

depth_count_median – median read coverage at variant sites

depth\_count – maximum read coverage of a variant

**'G \<max_var_1> \<max_var_2> …. \<max_var_err>'**

max_var_n – maximum read depth of nth most common variant

max_var_err – maximum read depth of errors

A line for each variant

**'V pos,var1,var2,….'**

pos – variant position

var1 – most common variant

var2 – second most common variant

etc.

an (\*) is placed next to the variant present in the reference

Continued on next page….

Finally there is a line for each flow

' **F pos,flow,group'**

pos – start position of the flow

flow – consists of a string of digit and symbols separated by commas

digit – 1 indicates the most common variant is found at this position, 2 indicates the second etc.

x – indicates that the bases at this position don't match any called variant or the reference base

_ – indicates that variant falls between the two reads of this pair

+ – indicates subsequent variants are on the forward strand

+s – indicates subsequent variants are on the forward strand and the read starts at the variant

- – indicates that subsequent variants are on the reverse strain

-s – indicates that subsequent variants are on the reverse strain and the read starts at the variant

e – indicates read ends on last variant