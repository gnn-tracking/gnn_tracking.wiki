## Syncing

We do not have network access on the compute node, so we need to run `wandb` in offline mode and do our syncing afterwards (from the head node). For that `cd` to `ray_results/tcn/` and run

```bash
for d in $(ls -t -d */);do cd $d; wandb sync --sync-all; cd ..; done
```

The first time you run, you might have to paste your `wandb` API key from `~/.wandb_api_key` when prompted.