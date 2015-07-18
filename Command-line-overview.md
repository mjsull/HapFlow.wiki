## Comand-line overview

Flow files can be created from the command-line using the following command.

```
$ python HapFlow.py –cl <sam_file> <vcf_file> <flow_file> <max_distance=1000>
```

Where

sam_File – sorted same file of aligned reads

vcf_file – vcf file of called variants

flow_file – file to write flows to

max_distance (optional) – maximum distance for to variants to be considered part of the same flow, set this to the maximum expected insert size.