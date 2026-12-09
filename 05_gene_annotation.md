BBD Metagenome: Gene Annotation
================
Lauren Wetzel
2026-12-08

Prokka step 7

Step 7: Find and annotate genes with Prokka

Prokka was used to identify genes within the selected genome bins and
assign putative names and functions to genes where possible. This
information helps identify the genes present within the BBD metagenome
and provides functional information for the metabolic pathway analysis.

First, change the working directory to the prokka folder.

“cd ~/bbd-metagenome/prokka”

The selected bin IDs from the CheckM analysis were displayed:

“cat ../checkm/bbd_topbins.txt”

One bin was selected to test the Prokka annotation workflow before
running it on all selected bins. The bin ID was assigned to a variable.
The workbook uses `metabat.5` as an example:

“bin=metabat.5”

Prokka was then run on the selected bin:

“prokka –cpus 2 –outdir \$bin –prefix
$bin ../metabat/bins_bbd/${bin}.fa”

The `--cpus 2` option limited Prokka to two CPUs. The output was saved
in a directory named after the bin.

The contents of the output directory were checked:

“ls metabat.5”

Prokka produced several output files. The `.tsv` file contains the gene
names and their inferred functional information, where available. This
file was used in the next stage of the analysis.

After testing the workflow on one bin, Prokka was run on all selected
bins using a SLURM script named `run_prokka.sh`. The script processed
the bin IDs listed in `bbd_topbins.txt` and annotated their
corresponding FASTA files.

The job was submitted using:

“sbatch run_prokka.sh”

Gene prediction and annotation of the most complete bins with Prokka.
Commands for this step were run in `prokka/`.
