BBD Metagenome: Assembly
================
Lauren Wetzel
2026-12-09

Step 2: Assembly of BBD Metagenome Metagenome assembly involves
combining sequencing reads to reconstruct longer DNA sequences called
contigs. Flye was used to assemble the BBD nanopore reads, with the
`--meta` option enabling metagenomic assembly. Start by changing the
directory into flye and create a symbolic link to bbd read data. “cd
~/bbd-metagenome/flye ln -s
/pvol/data/metagenome_assembly/bbd_0.1.fastq.gz .”

Make a shell script named run_flye_bbd.sh and save it inside the flye
directory. It should look like this “#!/bin/bash \#SBATCH –time=720
\#SBATCH –cpus-per-task=12 –mem=20gb

echo “Starting flye bbd in \$(pwd) at \$(date)”

flye –nano-hq bbd_0.1.fastq.gz –threads 12 –out-dir bbd –meta

echo “Finished flye bbd in \$(pwd) at \$(date)”

Flye produces an assembled FASTA file containing the reconstructed
contigs. These contigs represent the assembled DNA sequences from the
BBD metagenomic reads. Run the slurm script with “sbatch
run_flye_bbd.sh” You can monitor the job using “squeue”. This job will a
while to run. A slum-XXX.out will appear in your flye directory. Once it
is done running check to see if it worked wiht “sacct -j XXX
–format=JobID,State,MaxRSS,Elapsed” The State column should say
completed. Checking the job status and resource usage helped confirm
that the assembly completed and provided information about the computing
resources required for the analysis. Next check the finished assembly
“ls -l bbd/assembly.fasta” The resulting assembly.fasta file contains
the assembled contigs reconstructed from the original nanopore reads.
The resulting assembly was used as the input for the next stage of the
workflow, where MetaBAT 2 grouped contigs into genome bins.

Assembly of the BBD nanopore reads with Flye. Commands for this step
were run in `flye/`. Flye was run with the slurm script file
run_flye_bbd.sh
