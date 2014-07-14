This page lists the major new features added in the public version of SKIRT v7 (i.e. since moving to GitHub). The changes to the required software development environment are discussed [here](https://github.com/SKIRT/SKIRT/wiki/Migrating-from-SKIRT-v6). The 'technical' changes to the build procedure are listed [here](https://github.com/SKIRT/SKIRT/releases).

|Feature | Date committed | Commit hash
|:-------|:-----|:------
| Incorporate dust grain compositions for Forsterite, Enstatite, and Min's amorphous silicates | June 25, 2014 | git v7.1
| Allow combining built-in and imported stellar geometries (e.g. AGN plus SPH galaxy) -- **requires ski file upgrade**, see [here](https://github.com/SKIRT/SKIRT/wiki/Upgrading-your-ski-files) | June 27, 2014 | git 44-341e66e
| Allow providing dust properties in the input folder | June 29, 2014 | git 46-945a278
| Option to generate optical depth map as seen from the center | June 29, 2014 | git 47-246217d
| Fix optical depth normalization in ShellGeometry and TorusGeometry | June 30, 2014 | git 48-4717d12
| Move dust cell data into DustSystem and allocate dust absorption tables only when needed -> 5% performance increase and substantial memory savings when self-absorption is turned off | July 10, 2014  | git 52-168b1aa
| Report memory usage at the end of a simulation run | July 10, 2014 | git 53-524d86d
| Revise parallelization schemes for processing photon packages using lock-free recording in instruments and dust cells; allow number of photon packages up to 1e15; improve load balancing; space log messages by at least 3 seconds -- this change streamlines the code and will allow more effective MPI parallelization in the future | July 11, 2014 | git 58-b8c5326
| Add StellarSurfaceGeometry (a sphere with outward-only radiation) | July 14, 2014 | git 60-cc5ecc8
