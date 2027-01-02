# Pre- and post-processing scripts

Settings → Advanced can run a script before each rip starts
(**Pre-processing Script**) and another after it finishes
(**Post-processing Script**).

- Scripts must be executable (`chmod +x yourscript.sh`).
- The post-processing script receives the finished files as arguments.
- Both scripts get these variables in their environment:

| Variable | Meaning |
|---|---|
| `SPINDLE_HOOK` | `pre` or `post` |
| `SPINDLE_JOB_ID` | The job's identifier |
| `SPINDLE_MEDIA_TYPE` | The disc kind being ripped |
| `SPINDLE_SOURCE_PATH` | The source (mounted disc, folder or image) |
| `SPINDLE_OUTPUT_DIR` | The job's output directory |

The `SPINDLE_*` names replaced the older `AUTORIP_*` variables when the app
was renamed to Spindle.
