# Drive-by sensing with Amsterdam's transit network

Code and data for the paper:

> Mayar Ariss, An Wang, Sadegh Sabouri, Fabio Duarte and Carlo Ratti.
> **Drive-by Environmental Sensing Strategy to Reach Optimal and Continuous Spatio-Temporal Coverage Using Local Transit Network.**
> *Transportation Research Record* 2678(11), 2060–2074 (2024).
> [doi:10.1177/03611981241247051](https://doi.org/10.1177/03611981241247051)

The paper looks at how sensors mounted on Amsterdam's buses and trams can cover the city in space and time, and how to pick the set of lines that gives the best coverage with the fewest vehicles. This repository holds the notebooks used to compare transit routes and map their coverage.

The version used for the paper is tagged [`v1.0`](https://github.com/mayar-ariss/MIT.Sensing-Optimisation-AMS/releases/tag/v1.0).

## Contents

| Path | What it is |
| --- | --- |
| `similarity.ipynb` | Loads the GVB bus routes, measures how much each pair of routes overlaps using the symmetric segment-path distance (SSPD), and maps the results. |
| `fixed_modes_opt.ipynb` | Builds the tram network from node and link tables, counts how many lines use each link, and draws the trajectory heatmap. |
| `bus_lines_data/` | 33 GVB bus routes as GeoJSON, exported from [Transitland](https://www.transit.land/) (Netherlands GTFS feed `f-u-nl`, fetched 28 February 2023). |

## Data

`similarity.ipynb` runs on the bus routes included here.

`fixed_modes_opt.ipynb` also needs two tram tables that are not in this repository: `datasets/tram_nodes_ams.csv` and `datasets/tram_links_ams.csv`. Place them in a `datasets/` folder next to the notebook before running it. The notebook writes `tramlinks.csv`, `nodelinks.csv` and `count_tram_links.csv` as outputs.

## Requirements

The notebooks were run with Python 3.8. Install the dependencies with:

```bash
pip install -r requirements.txt
```

`traj_dist`, which computes the trajectory distances, is not maintained on PyPI for recent Python versions. Install it from [its GitHub repository](https://github.com/bguillouet/traj-dist) in a Python 3.8 environment; it needs Cython and a C compiler.

## Citation

If you use this code or data, please cite the paper above. GitHub's **Cite this repository** button gives the reference in APA and BibTeX.

## Licence

MIT, © 2023 MIT Senseable City Lab. See [LICENSE](LICENSE).
