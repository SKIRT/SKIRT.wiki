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
| Optimize PhotonPackage and DustGridPath classes for a 10% speedup | July 27, 2014 | git 67-220e2df
| Remove unused min/maxSize attributes from Zubko*GrainSizeDistribution (requires a ski file upgrade when using these classes) | July 28, 2014 | git 68-be46407
| Add grain size distribution to specify a single grain size | July 28, 2014 | git 69-8a94422
| Add options for flux output style (neutral, wavelength, frequency) and list units in SED data files | Aug 19, 2014 | git 76-5fd2f93
| Add spherical hole geometry decorator | Aug 26, 2014 | git 77-384ef4e
| Allow MultiFrameInstrument to output a seperate file for each stellar component | Aug 26, 2014 | git 78-daa8d20
| Fix warnings/errors produced by Intel compiler v15  | Sep 3, 2014 | git 85-35bbbe6
| Add SolarPatchGeometry | Sep 22, 2014 | git 91-ce5990d
| Add SpiralStructureGeometry | Sep 24, 2014 | git 92-a6a2f1c
| Remove ExpDiskSpiralArmsGeometry; use SpiralStructureGeometry decorator instead (requires a ski file upgrade when using this geometry) | Oct 8, 2014 | git 101-bb20df5
| Perform early dust self-absorption cycles with less photons; add emissionBoost option | Oct 8, 2014 | git 103-3c44c85
| Add RotateGeometry | Oct 27, 2014 | git 112-afe2193
| Support multi-core build | Nov 18, 2014 | git 170-49bc4f9
| Add SPHGeometry so that SPH densities can be used with decorators | Dec 10, 2014 | git 272-b6b0f13
| Turn off collection and write down for instrument frames that are trivially zero (e.g. dust emission for a simulation without dust emission) | Dec 11, 2014 | git 285-5192148
| Fix problem with instrument arrays and FITS files larger than 16GB | Dec 17, 2014 | git 314-eb975a6
| Support MPI parallelization for SKIRT simulations (shooting photon packages and calculating dust emission spectra) | Jan 7, 2015 | git 321-b838e7d (v7.2)
| Add SkirtMakeUp, a wizard-like GUI to configure ski/fski files | Jan 7, 2015 | git 321-b838e7d (v7.2)
| Rename geometry decorator classes to consistently end in 'Decorator' (requires a ski file upgrade when using geometry decorators) | Jan 9, 2015 | git 329-47bede5
| Implement SPH-based star bursting H II regions with MAPPINGS III SEDs | Jan 27, 2015 | git 346-586550a
| Launch photons from stellar SPH particles using proper Gaussian kernel (small change to output for stellar systems imported from SPH) | Jan 27, 2015 | git 346-586550a
| Add 'Combine' and 'Crop' geometry decorators | Feb 16, 2015 | git 387-06e76d5
| Add grain compositions for amorphous hydrocarbon, enstatite and forsterite | Feb 16, 2015 | git 387-06e76d5
| Add 'ReadFits' geometry defining a 3D density distribution from a 2D observed image | Feb 16, 2015 | git 387-06e76d5
| Add extra bands for luminosity normalization | Feb 27, 2015 | git 402-ea1fddd
| Fix an issue for hierarchical grids where a photon package could get stuck in a dust cell | Mar 2, 2015 | git 403-ad0b415
| Fix several issues in ReadFitsGeometry class | Mar 11, 2015 | git 405-492776b
| Add the LaserGeometry class | Apr 18, 2015 | git 419-d1ef411
| Add the Cub- and SpheBackgroundGeometry classes | Apr 18, 2015 | git 419-d1ef411
| Add the SpectralLuminosityStellarCompNormalization class | Apr 18, 2015 | git 419-d1ef411
| Fix bug in UniformSmoothingKernel causing clumps to be way too heavy | Apr 18, 2015 | git 419-d1ef411
| Minor improvements in memory management (Array, TransientDustEmmissivity) | Apr 18, 2015 | git 419-d1ef411
| Parallelize calculation of dust density during setup with MPI as well as threads | May 20, 2015 | git 458-ff248ca
| Streamline format of column text files (consistent header style, use spaces rather than tabs) | May 20, 2015 | git 458-ff248ca
| Fix crash in SkirtMakeUp when editing values with allowed range "value>0" | May 20, 2015 | git 458-ff248ca
| Fix multi-threading for panchromatic simulation without MPI (problem introduced May 20) | June 8, 2015 | git 471-8545ac5
| Add classes to import AMR data using spherical coordinates | Sep 3, 2015 | git 547-d777ddd
| In FullInstrument, write down scattered dust emission flux separately (text columns in SED output files CHANGED) | Sep 3, 2015 | git 547-d777ddd
| Fix two-phase dust grid | Sep 3, 2015 | git 547-d777ddd
| Add CylindricalCavityGeometryDecorator | Sep 3, 2015 | git 547-d777ddd
| Correct rotation matrix in RotateGeometryDecorator when sin(gamma)!=0 | Sep 3, 2015 | git 547-d777ddd
| Allow anisotropic inner radius for torus (implemented for dust geometry only) | Sep 3, 2015 | git 547-d777ddd
| Add two new properties to the MonteCarloSimulation class that decide when a photon package can be declared dead. The minimum weight reduction factor specifies that a photon package needs to have reduced its weight by a certain factor. We can also require that a photon package experiences a number of scattering events. This number is wavelength-dependent; in particular, it scales with the total dust extinction coefficient. | Sep 3, 2015 | git 547-d777ddd
| Merge SPH starbust capability into SPHStellarComp -- **requires ski file upgrade** | Sep 3, 2015 | git 547-d777ddd
| Allow importing velocity information for SPH particles, causing a corresponding doppler shift in the SED of each particle | Sep 3, 2015 | git 547-d777ddd