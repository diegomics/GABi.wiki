**First run takes longer** as containers need to be built.

In the GABi folder run:

#### On HPC/Server/Cluster using [Slurm](https://slurm.schedmd.com/) (see _Common Troubleshooting_ for a slurm job script example):
```bash
conda activate GABi_env
nohup snakemake --profile execution/slurm &
```
> A convenient way to check which particular rules are running on the jobs is:<br>
> `squeue --me -S -t,i -o "%.10i %.9P %.12j %.2t %.10M %.11l %.4C %.7m %R | %k"` (or use -u $USER instead of --me).

#### On Local Computer:
```bash
conda activate GABi_env
setsid nohup snakemake --profile execution/local &
```

#### About the Command:
- `setsid` starts Snakemake detached from your terminal, so neither Snakemake nor the jobs it runs are stopped if you close the terminal or lose connection to the server/cluster
- Prefer `tmux` or `screen`? Running `nohup snakemake --profile execution/local &` inside one of them works just as well
- `nohup` writes all output to a `nohup.out` file in the GABi folder. Follow the run with `tail -f nohup.out`
- The trailing `&` runs the command in the background, allowing you to continue using the terminal
- Your terminal may report the command as `Done` right away. That is just `setsid` handing Snakemake off; it keeps running (check with `pgrep -fa snakemake`)

> ⚠️ `nohup` alone could not be enough, especially on a local computer: it keeps Snakemake itself alive, but jobs running inside Apptainer containers can still be killed when the terminal closes.

#### Dry Run (Recommended):
Before running the full pipeline, perform a dry run to check what will execute and catch any errors:

```bash
snakemake --profile execution/slurm --dry-run
```

You can also inspect:
- `GABi_results/data_config.yaml`
- `GABi_results/download_manifest.json`

#### Common Troubleshooting:
- If your process was killed or stopped abruptly, Snakemake might complain about incomplete files when you try to run it again. We can tell Snakemake to identify and rerun those incomplete parts (and always a good idea to try a dry-run first, -n):

```bash
snakemake --profile execution/local --rerun-incomplete -n
```

- If some jobs failed with `died with <Signals.SIGHUP: 1>` (or a job log ends with `Hangup`), the terminal that started GABi was closed while those jobs were running. Start GABi again with `setsid` as shown above: Snakemake will only rerun the failed jobs.
- If Snakemake was suddenly killed, it might leave a hidden lock on your working directory to prevent other processes from overwriting files, and will tell you the directory is locked. You need to unlock it first before proceeding with the run command: `snakemake --unlock`
- If correct output files were already created by a previously killed job, but Snakemake isn't recognising them, you can tell the pipeline to accept them without re-running by updating their timestamps using `snakemake --touch`. **Use this with caution:** double-check that those files are complete and not corrupted or empty, otherwise invalid data will propagate downstream!
- Some HPC systems do not allow users to keep processes running on the login node, even if those processes consume virtually no resources. This is the case for our Snakemake workflow in Slurm mode, which only submits jobs to the queue. In such cases, the pipeline can be executed from a Slurm job script, for example:

```bash
snakemake --profile execution/local --rerun-incomplete -n
```

- If Snakemake was suddenly killed, it might leave a hidden lock on your working directory to prevent other processes from overwriting files, and will tell you the directory is locked. You need to unlock it first before proceed with the run command: `snakemake --unlock`
- If correct output files were already created by a previously killed job, but Snakemake isn't recognising them, you can tell the pipeline to accept them without re-running by updating their timestamps using `snakemake --touch`. **Use this with caution:** double-check that those files are complete and not corrupted or empty, otherwise invalid data will propagate downstream!
- Some HPC systems do not allow users to keep processes running on the login node, even if those processes consume virtually no resources. This is the case for our Snakemake workflow in Slurm mode, which only submits jobs to the queue. In such cases, the pipeline can be executed from a Slurm job script, for example:

```bash
#!/bin/bash

#SBATCH -J gabi_controller
### Add your Slurm parameters here (partition, std out, etc.)
#SBATCH --cpus-per-task=1
#SBATCH --mem=9G
#SBATCH --time=5-00:00:00

conda activate GABi_env # or the way you use to load the conda env in a job script
module load apptainer   # or the way apptainer is made available on your cluster

# Prevent common issues with Slurm environment variables and Snakemake
for var in $(env | grep -i "^SLURM_" | cut -d= -f1); do
    unset "$var"
done

cd GABi
snakemake --profile execution/slurm
```





