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