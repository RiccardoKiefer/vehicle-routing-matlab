# Vehicle Routing Heuristics in MATLAB

Business Analytics coursework on the capacitated vehicle routing problem. The project compares ways to build routes and improve them using local search.

- `test_sweep.m` builds an initial solution with Sweep clustering and nearest-neighbour routing, then applies Tabu Search.
- `ts.m` builds a solution with the Savings heuristic and applies Tabu Search.
- `DoSwap.m`, `DoInsertion.m` and `DoReversion.m` define local route moves.

Open the repository folder in MATLAB and run `test_sweep` or `ts`. Both examples use `instances/101_200_8_817.mat` and display routes and cost by iteration. The other MAT files in `instances/` are alternative exercise inputs. The TXT files are retained as additional coursework inputs.

The inputs in this folder are the copies from the coursework. Their original distribution terms were not documented in the source folders.
