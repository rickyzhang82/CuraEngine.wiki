# Generate data file from modified Cura
1. Build Cura from [my branch](https://github.com/rickyzhang82/CuraEngine/tree/dev-optimize-parts-path-planning). See developer guide in [wiki](https://github.com/rickyzhang82/CuraEngine/wiki/Cura-engine-developer's-guide)
1. Load and slice any STL model into Cura.
1. Get the output from /tmp folder:
   - /tmp/parts_by_layers.txt, /tmp/parts_order.txt, /tmp/parts_points_pairs.txt
1. run part viewer from matplotlib: Ricky@imac:~/repo/github/CuraEngine/utils$ ./run_parts_viewer.sh


# Data file format
I output three text files related to part order optimization. Here are their data format.

1. [Part data file format.](https://gist.github.com/rickyzhang82/33831c6d5a3eaaa3de3ffb5122f15b69)
1. [Entry point and exit point of part data file format](https://gist.github.com/rickyzhang82/a6b62a2948c4e1e2fe8893f7cc7160aa)
1. [Part optimized order file (order by current sub par algorithm)](https://gist.github.com/rickyzhang82/b813df9f45defa11d2e89500203aced5)