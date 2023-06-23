# Installing the software on Della

## Logging in to della

1. Make sure you use the VPN

2. Run

```
ssh <username>@della-gpu@princeton.edu
```

Type `checkquota` to check quota.


## Step 1: Installing the mamba environment

Limited disk space in home directory, environments to be created in `/scratch/gpfs`

### Create a new folder in `/scratch/gpfs`

```bash
cd /scratch/gpfs
mkdir $USER
```

### Install micromamba

```bash
export MAMBA_ROOT_PREFIX=/scratch/gpfs/$USER/micromamba
curl -Ls https://micro.mamba.pm/api/micromamba/linux-64/latest | tar -xvj bin/micromamba
eval "$(./bin/micromamba shell hook -s posix)"
./bin/micromamba shell init -s bash -p /scratch/gpfs/$USER/micromamba/
```

Let's check

```bash
echo $MAMBA_ROOT_PREFIX
```

should point to `/scratch/gpfs/$USER/micromamba`

## Step 2 Installing our environment

```bash
cd
git clone https://github.com/gnn-tracking/gnn_tracking.git
cd gnn_tracking/environments
micromamba env create --name gnn --file default.yml
```

## Step 3: Testing the installation

```
cd ..
# you should be in the top dir of the gnn_tracking package now
pytest
```

# Running your first Jupyter notebook on the SLURM scheduler

1. [your machine] Connect to the Princeton VPN
2. Think of a random number between 6000 and 9000. We’ll use 8945 (but yours MUST be different)
3. [your machine] Log in to della-gpu: `ssh -L 8945:localhost:8945 kl5675@della-gpu.princeton.edu`
4. [della-gpu] Start tmux by typing `tmux`
5. [della-gpu] Split window in two with `Ctrl-B % `
6. [della-gpu] In the left window, allocate resources with `salloc --nodes=1 --ntasks=1 --time=01:00:00 --cpus-per-task=1` ; this is going to log you into a compute node. It’s going to tell you its name, e.g., `della-r4c4n13` (we’ll need that later)
7. [della-r4c4n13] `micromamba activate gnn`
8. [della-r4c4n13] `jupyter notebook --port 8945 --no-browser` ; Double check that in the URLs that are displayed you see localhost:8945  
9. [della-gpu] in the right window, type `ssh -N -L 8945:localhost:8945 della-r4c4n13` (the name from before)
10. [your machine] Open your browser and copy the link that is shown in step 8

# Requesting real resources

[This page](https://researchcomputing.princeton.edu/systems/della) has all the information on the della cluster.

In particular, you will need to modify the above command as follows. To get a 40GB OR 80GB node:

```bash
salloc --nodes=1 --ntasks=1 --time=01:00:00 --cpus-per-task=1 --gres=gpu:1
```

to get a node with 80GB:

```bash
salloc --nodes=1 --ntasks=1 --time=01:00:00 --cpus-per-task=1 --gres=gpu:1 --constraint=gpu80
```
