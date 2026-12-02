# STA 556 Homework 4: Simulation and Resampling

Karl Reger · Fall 2026

The completed work is `notebooks/homework4.ipynb` (outputs saved from a
Restart & Run All). It is submitted on Canvas as the notebook file; the repository is at https://github.com/Naalu/sta556-homework-4.

- **Parts 1–2:** Monte Carlo probability and stability for three count
  distributions: Poisson, zero-inflated Poisson, and Arfwedson (classical
  occupancy), each checked against its exact value.
- **Parts 3–4:** bootstrap interval and permutation test for the difference
  in mean chick weight between sunflower and soybean feeds in R's `chickwts`.
- **Part 5:** reproducibility checklist.

## Layout

```
data/chickwts.csv      R datasets::chickwts via Rdatasets (71 chicks, weight + feed)
notebooks/homework4.ipynb
figures/               PNGs written by the notebook
pyproject.toml, uv.lock, requirements.txt
```

## Reproduce

```bash
uv sync
cd notebooks
uv run jupyter nbconvert --to notebook --execute --inplace homework4.ipynb
```

Run from `notebooks/`; paths in the notebook are relative to it. Seed: 556.
If `data/chickwts.csv` is missing the notebook downloads it.
