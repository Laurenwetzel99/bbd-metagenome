BBD Metagenome: Metabolic Pathways
================
Lauren Wetzel
2026-12-08

Step 8

Step 8: Infer metabolic pathways with MinPath

MinPath was used to infer metabolic pathways from the functional
information assigned to genes by Prokka. It uses the annotated genes in
each genome bin to infer the minimal set of biological pathways that can
explain the genes present.

First, change the working directory to the minpath folder.

“cd ~/bbd-metagenome/minpath”

The Prokka annotation file for one bin was examined:

“head ../prokka/metabat.5/metabat.5.tsv”

The Prokka `.tsv` file contains information about each gene, including
its gene ID and Enzyme Commission (EC) number, where available. For
MinPath input, only the gene ID (column 1) and EC number (column 5) were
required.

The following command was used to extract these two columns:

“head ../prokka/metabat.5/metabat.5.tsv \| awk -F ‘’{print \$1,\$5}’”

The output was then filtered to include only genes with an EC number:

“head ../prokka/metabat.5/metabat.5.tsv \| awk -F ‘’\$5{print \$1,\$5}’”

The output was formatted as tab-separated data and the header line was
removed:

“head ../prokka/metabat.5/metabat.5.tsv \| awk -F ‘’\$5{OFS=”;print
\$1,\$5}’ \| grep -v ‘^locus’”

The `head` command was replaced with `cat` to include all genes rather
than only the first 10 lines. The resulting data were saved as a MinPath
input file:

“cat ../prokka/metabat.5/metabat.5.tsv \| awk -F ‘’\$5{OFS=”;print
\$1,\$5}’ \| grep -v ‘^locus’ \> metabat.5.ec”

MinPath was then run on this input file:

“minpath -ec metabat.5.ec -report metabat.5.ec.report -details
metabat.5.ec.details”

The report was examined to review the inferred pathways:

“head metabat.5.ec.report”

The report includes pathway identifiers, the number of gene families
associated with each pathway, the number detected in the genome, and
whether MinPath retained the pathway in its minimal set.

Once the initial test was complete, the Prokka job was checked to
confirm that annotation of all selected bins had finished. The job queue
was checked using `squeue`, and the output log could be examined using:

“tail ../prokka/slurm-XXX.out”

After Prokka had finished, MinPath input files were prepared for all
selected bins using:

“while read bin;do cat ../prokka/$bin/${bin}.tsv \| awk -F
‘’\$5{printf(”%sinPath was then run on every bin:

“while read bin;do minpath -ec \${bin}.ec -report \${bin}.ec.report
-details \${bin}.ec.details; done \< ../checkm/bbd_topbins.txt”

The resulting reports were searched for two pathways of interest. The
first was the photosynthesis light reactions pathway (PWY-101), which
includes components of Photosystem I and Photosystem II:

“grep ‘PWY-101’ \*.ec.report”

The second pathway was the superpathway of tetrathionate reduction
(PWY-5360), which includes enzymes involved in sulfur reduction:

“grep ‘PWY-5360’ \*.ec.report”

These results were used to examine the distribution of these pathways
across the genome bins and assess the evidence supporting their
presence.

Metabolic pathways inferred from the Prokka annotations with MinPath.
Commands for this step were run in `minpath/`.
