# Computational Intelligence Labs

This repository contains coursework for the Computational Intelligence (CI)
master's course from Polytechnic of Turin: three laboratory exercises and a larger final project.
Most work is organized as Jupyter notebooks, with supporting datasets, plots, and
saved results kept alongside the relevant exercise.

## Repository contents

| Folder | Topic | What you'll find |
| --- | --- | --- |
| [`lab1-set-cover/`](lab1-set-cover/) | Set Cover | [`set-cover.ipynb`](lab1-set-cover/set-cover.ipynb) compares three approaches: cost removal, greedy selection, and simulated annealing. The folder's [README](lab1-set-cover/README.md) describes the results; `plots/` contains solution plots. |
| [`lab2-tsp/`](lab2-tsp/) | Traveling Salesman Problem (TSP) | [`tsp.ipynb`](lab2-tsp/tsp.ipynb) implements and tests a greedy heuristic and an Inver-Over algorithm. `cities/` contains the country datasets, and the folder's [README](lab2-tsp/README.md) explains the approaches. |
| [`lab3-n-puzzle/`](lab3-n-puzzle/) | n-puzzle | [`n_puzzle.ipynb`](lab3-n-puzzle/n_puzzle.ipynb) explores Depth-First Search, Breadth-First Search, and A* search. See the folder's [README](lab3-n-puzzle/README.md) for algorithm notes and limitations. |
| [`project-work-symbolic-regression/`](project-work-symbolic-regression/) | Symbolic regression | [`project.ipynb`](project-work-symbolic-regression/project.ipynb) develops a genetic-programming approach for fitting expressions to datasets. The folder also includes the solution functions in [`s331998.py`](project-work-symbolic-regression/s331998.py), datasets in `data/`, visualizations in `plots/`, saved populations in `solutions/`, and the project report PDF. More detail and reported results are in the folder's [README](project-work-symbolic-regression/README.md). |

## Getting started

Open the notebook for the lab or project you want to explore and run its cells
in order. Each exercise is kept in its own folder; there is no shared
repository-wide environment or dependency file. Lab 2 has a
[`pyproject.toml`](lab2-tsp/pyproject.toml) with its Python and package
dependencies. Check the README in each exercise folder for further context.
