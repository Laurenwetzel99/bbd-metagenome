BBD Metagenome: Binning
================
Lauren Wetzel
2026-12-08

Step 3:Binning with metabat

Binning groups assembled contigs that are likely to originate from the
same genome. MetaBAT 2 was used to group the contigs from the BBD
metagenome assembly into genome bins.

First, change the working directory to the metabat folder. “cd
~/bbd-metagenome/metabat”

The working directory was changed to metabat/, where the binning
commands were run and the resulting genome bins were stored.

Next extract depth information “cat ../flye/bbd/assembly_info.txt \|
grep -v ‘\#’ \| awk ’{OFS=”;print \$1,\$3}’ \> depths_bbd.txt”

The assembly information file was used to extract the contig names and
their sequencing depth values. These values were saved in depths_bbd.txt
for use by MetaBAT 2.

Once you have the depth information you need to reorder the contigs
based on depth with “cat depths_bbd.txt \| awk ‘{print \$1}’ \| xargs
samtools faidx ../flye/bbd/assembly.fasta \> assembly_bbd_ordered.fasta”

The contigs were reordered in the FASTA file to match the order of the
depth information. This produced assembly_bbd_ordered.fasta, which was
used as the sequence input for MetaBAT 2.

Next run metabat “metabat2 -i assembly_bbd_ordered.fasta -a
depths_bbd.txt –cvExt -o bins_bbd/metabat –seed 5”

MetaBAT 2 used the assembled contigs and their sequencing depth
information to group contigs into genome bins. These bins were used in
the next stage of the workflow, where CheckM assessed their completeness
and contamination.

Binning of the assembled contigs into genomes with MetaBAT 2. Commands
for this step were run in `metabat/`.
