BBD Metagenome: Bin Quality
================
Lauren Wetzel
2026-12-08

Step 4: Checking bin quality with checkm

CheckM was used to assess the quality of the genome bins by estimating
their completeness and contamination. These measurements help identify
the most complete and reliable bins for further analysis.

First, change the working directory to the checkm folder. “cd
~/bbd-metagenome/checkm”

We need to find the largest contig in the bbd assembly. We can sort from
smallest to largest with “cat ../flye/bbd/assembly.fasta \| bioawk -c
fastx ‘{print length($seq),$name}’ \| sort -n”

Once you have the display find your longest contig. The code will say
contig_XX replace this with your contig. This command calculates the
length of each contig in the assembly and sorts the results from
shortest to longest. The longest contig was identified from the output
and used in the following step.

Completeness and contamination of each bin, estimated with CheckM, and
selection of the most complete bins for further analysis. Commands for
this step were run in `checkm/`.
