# Running Records and Energy Models

**Charles Bibeau Laforce** and I built this project for MAT3450, a mathematical modeling course at Université de Montréal. We study the progression of men's running performances through two approaches: historical models of the 100 m and an energy-balance model covering several distances.

The main question is how much an observed trend can tell us about future records. A curve can fit the past well without predicting later performances accurately, and a horizontal asymptote is not automatically a physiological limit. We use chronological tests and an energy model to examine those distinctions with actual running data.

The [report](./Rapport.pdf) and [notebook](./notebook.ipynb) are in French. The notebook includes saved outputs, and the input data are included in the repository.

## Two histories of the same event

The historical analysis uses **49 seasons, from 1977 to 2025**, with sources recorded in the CSV files. We distinguish two targets:

| Series | What it describes | Example: 2023 |
|---|---|---:|
| Season best | Fastest valid time recorded in that year | 9.83 s |
| Cumulative record | Best time already achieved by the end of that year | 9.58 s |

A slower season does not erase an existing record. We reconstruct the record series from the annual performances and the **9.95 s record already known in 1976**. The two series describe the same history, but they answer different prediction questions and are fitted separately.

## Historical models and chronological tests

We compare exponential and logistic trends with two simple references: a straight line and the last known value held constant.

```math
\begin{aligned}
m_{\mathrm{exp}}(y) &= L+C\exp[-k(y-y_0)],\\
m_{\mathrm{log}}(y) &= L+\frac{U-L}{1+\exp[k(y-\tau)]}.
\end{aligned}
```

The exponential assumes that gains slow continuously. The logistic allows an initially slow change, a faster phase and a later slowdown. For the exponential, the anchored version must pass through the first observation; the free version also estimates the initial level. Both keep the same reference year.

Parameters are fitted by least squares. We then evaluate forecasts on years excluded from fitting:

| Fitting years | Test years | Purpose |
|---|---|---|
| 1977–2005 | 2006–2025 | Long forecast before Bolt's records |
| 1977–2020 | 2021–2025 | Recent five-year forecast |
| 1977–2025 | 2026–2030 | Updated scenarios, with no future observations in this corpus |

MAE measures the average absolute error in seconds; MAPE expresses it relative to observed times. RMSE is also used to describe the least-squares fit and examine sensitivity to the asymptote. Record forecasts retain the best time already known until a faster modeled time replaces it.

The recent test gives different answers depending on the target:

| Model, fitted through 2020 | Record MAE, 2021–2025 | Season-best MAE, 2021–2025 |
|---|---:|---:|
| Last known value | **0.0 ms** | 86.0 ms |
| Straight line | 54.6 ms | 81.4 ms |
| Anchored exponential | 14.5 ms | 53.2 ms |
| Free exponential | 51.5 ms | 38.9 ms |
| Logistic | 43.9 ms | **22.0 ms** |

The constant is exact for these five annual record states because the record remains at 9.58 s. The logistic performs best on the recent seasons, but it does not win the earlier test or the average comparison over six rolling five-year blocks. There is no overall winner across the evaluations.

After refitting through 2025, the logistic record model gives **9.5526 s for 2030**, about 27 ms below Bolt's 9.58 s. This is an updated scenario, separate from the models used in the 2021–2025 test. The exponential record asymptotes reach their numerical lower bound, which makes their long-term limits difficult to interpret.

![Historical trends fitted through 2025 and extended to 2035](./resultats/figures/comparaison_tendances_records_saisons.png)

The figure uses the complete 1977–2025 fit. Its extension to 2035 illustrates model behavior; the report's numerical scenarios are for 2030.

## An energy model across distances

The second approach uses a reduced version of the Péronnet–Thibault framework. Available power combines a finite anaerobic contribution and a gradually increasing aerobic contribution. A predicted race time solves the balance between available and required power.

We estimate two parameters from the **200 m, 400 m and 800 m** records, then examine transfer to distances excluded from that calibration:

| Held-out distance | Reference time | Modeled time | Signed difference |
|---|---:|---:|---:|
| 100 m | 9.580 s | 9.745 s | +1.72% |
| 1,500 m | 206.000 s | 208.023 s | +0.98% |

The fitted profile combines records from different athletes, rather than physiological measurements of one runner. At fixed aerobic power and running cost, reproducing Bolt's 9.58 s would require about **3.22% more effective anaerobic capacity** than this fitted profile.

![Energy-model errors and modeled energy contributions by distance](./resultats/figures/energie_distances.png)

The relay provides a transfer check: four modeled standing-start 100 m times total **38.98 s**, compared with the Jamaican relay reference of **36.84 s**. Flying starts, bends and baton exchanges require an adapted model. The historical and energy analyses do not establish a universal lower bound on human race times.

## Repository

| File or folder | Role |
|---|---|
| [`notebook.ipynb`](./notebook.ipynb) | Complete analysis, figures, interpretation and numerical checks |
| [`Rapport.pdf`](./Rapport.pdf) | Twenty-page report, crediting both authors; student identifiers are omitted from the public copy |
| [`donnees/`](./donnees/) | The three CSV files required to run the notebook, with source information |
| [`resultats/`](./resultats/) | Saved tables and figures; regenerated when the notebook runs |
| [`requirements.txt`](./requirements.txt) | Versions used for the verified run |

## Run the notebook

Use Python 3.12. Download and extract the **whole repository**, or clone it:

```bash
git clone https://github.com/CFMateo/running-records-and-energy-models.git
cd running-records-and-energy-models
python -m venv .venv
```

Activate the environment with `.\.venv\Scripts\Activate.ps1` on Windows, or `source .venv/bin/activate` on macOS/Linux. Then run:

```bash
python -m pip install -r requirements.txt
jupyter lab notebook.ipynb
```

Restart the kernel and run all cells in order. Keep `notebook.ipynb` alongside the `donnees/` folder: downloading only the notebook omits its inputs. The calculations use local data and do not download anything. Tables and figures are written to `resultats/`.

## Sources and authors

The CSV files retain their performance sources. The energy references use a fixed compilation dated **17 April 2025**, not an automatically updated record list. The main modeling references are [Weiss et al. (2016)](https://doi.org/10.1080/17461391.2015.1042526), [Nevill and Whyte (2005)](https://doi.org/10.1249/01.mss.0000181676.62054.79), [Péronnet and Thibault (1989)](https://doi.org/10.1152/jappl.1989.67.1.453), and [Patoz et al. (2024)](https://doi.org/10.3389/fphys.2024.1397946). The report explains what is taken from those models and what is fitted and tested here.

Developed by **Mateo Coda-Forno** and **Charles Bibeau Laforce**. I maintain this repository.
