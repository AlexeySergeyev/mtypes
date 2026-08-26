# Running notebooks

## Rerun numbered notebooks

Run this command from the `notebooks` directory. It executes notebooks whose
filenames contain only an asteroid number, in numeric order, and saves the new
outputs in place. Non-numbered notebooks are skipped.

```bash
uv pip install nbconvert --python ../.venv/bin/python

failed_notebooks=""

for notebook in $(printf '%s\n' [0-9]*.ipynb | sort -n); do
    echo "START $notebook"

    if MPLBACKEND=Agg ../.venv/bin/python -m jupyter nbconvert \
        --execute \
        --to notebook \
        --inplace \
        --ExecutePreprocessor.timeout=1800 \
        --ExecutePreprocessor.startup_timeout=120 \
        --log-level=WARN \
        "$notebook"
    then
        echo "DONE $notebook"
    else
        echo "FAILED $notebook"
        failed_notebooks="$failed_notebooks $notebook"
    fi
done

echo "Failed notebooks:${failed_notebooks:- none}"
```

`MPLBACKEND=Agg` prevents plotting code from opening GUI windows during the
batch run. Each notebook has a 30-minute per-cell timeout and a two-minute
kernel startup timeout. A failure in one notebook does not stop the remaining
notebooks from running.
