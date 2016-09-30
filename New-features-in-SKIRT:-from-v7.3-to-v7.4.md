This page lists the changes to SKIRT that occurred after version 7.3 (December 23, 2015), in chronological order.

|Feature | Date committed | Commit hash
|:-------|:-----|:------
| Don't crash when the list of imported stellar SPH particles is empty | Jan 8, 2016 | b4286e0
| Fix an important error in the calculation of polarization | Jan 28, 2016 | b508ce6
| Allow SPH dust particle masses to be negative | Jan 29, 2016 | 180991c
| Replace crop and cavity decorators by clip decorators that perform both functions | Mar 16, 2016 | 88a35b7
| Adjust polarization sign conventions to fully match IAU recommendations | Jun 22, 2016 | 6db5aec
| Before building Voronoi grid, remove sites that are too close to each other | Aug 23, 2016 | 845058f
| Add synthetic circular polarization option to electron dust mix | Sep 19, 2016 | 214785a
| Substantial update to multiprocessing capabilities: introduce data parallelization mode (-d command line option) and streamline task parallelization mode | Sep 30, 2016 | v7.4 03f9ce5