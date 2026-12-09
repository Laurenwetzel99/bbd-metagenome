BBD Metagenome: Taxonomy
================
Lauren Wetzel
2026-12-09

Step 6: Perform taxonomic classification with GTDB-Tk

GTDB-Tk was used to classify the genome bins selected during the CheckM
analysis. The selected bins were copied into the `genomes/` directory,
which provides the input files for the classification workflow.

The following command iterates through the selected bin IDs and displays
each ID:

“while read bin;do echo \$bin;done \< ../checkm/bbd_topbins.txt”

The bin IDs were then used to construct the file paths for the
corresponding FASTA files:

“while read bin;do echo”../metabat/bins_bbd/\${bin}.fa”;done \<
../checkm/bbd_topbins.txt”

The following command copies the selected FASTA files into the
`genomes/` directory:

“while read bin;do cp”../metabat/bins_bbd/\${bin}.fa” genomes;done \<
../checkm/bbd_topbins.txt”

The contents of the `genomes/` directory were checked to confirm that
the bin files had been copied:

“ls genomes”

GTDB-Tk was run using a SLURM script named `run_gtdbtk.sh`. The
`classify_wf` workflow was used to assign taxonomic classifications to
the selected genome bins.

\[INSERT YOUR EXISTING GTDB-Tk SLURM SCRIPT HERE, UNCHANGED\]

The job was submitted using:

“sbatch run_gtdbtk.sh”

Once the job had finished, the classification summary file was checked:

“ls -l out/gtdbtk.bac120.summary.tsv”

The summary file contains the taxonomic classification results produced
by GTDB-Tk. It was copied from the output directory into the main
`gtdbtk/` directory so it could be included in the GitHub repository:

“cp out/gtdbtk.bac120.summary.tsv .”

Taxonomic classification of the most complete bins with GTDB-Tk.
Commands for this step were run in `gtdbtk/`.
