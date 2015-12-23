This page lists the changes to SKIRT between version 7.2 (January 7, 2015) and version 7.3 (December 23, 2015), in chronological order.

|Feature | Date committed | Commit hash
|:-------|:-----|:------
| Rename geometry decorator classes to consistently end in 'Decorator' (requires a ski file upgrade when using geometry decorators) | Jan 9, 2015 | 47bede5
| Implement SPH-based star bursting H II regions with MAPPINGS III SEDs | Jan 27, 2015 | 586550a
| Launch photons from stellar SPH particles using proper Gaussian kernel (small change to output for stellar systems imported from SPH) | Jan 27, 2015 | 586550a
| Add 'Combine' and 'Crop' geometry decorators | Feb 16, 2015 | 06e76d5
| Add grain compositions for amorphous hydrocarbon, enstatite and forsterite | Feb 16, 2015 | 06e76d5
| Add extra bands for luminosity normalization | Feb 27, 2015 | ea1fddd
| Fix an issue for hierarchical grids where a photon package could get stuck in a dust cell | Mar 2, 2015 | ad0b415
| Add 'ReadFits' geometry defining a 3D density distribution from a 2D observed image | Mar 11, 2015 | 492776b
| Add the LaserGeometry class | Apr 18, 2015 | d1ef411
| Add the Cub- and SpheBackgroundGeometry classes | Apr 18, 2015 | d1ef411
| Add the SpectralLuminosityStellarCompNormalization class | Apr 18, 2015 | d1ef411
| Fix bug in UniformSmoothingKernel causing clumps to be way too heavy | Apr 18, 2015 | d1ef411
| Minor improvements in memory management (Array, TransientDustEmmissivity) | Apr 18, 2015 | d1ef411
| Parallelize calculation of dust density during setup with MPI as well as threads | May 20, 2015 | ff248ca
| Streamline format of column text files (consistent header style, use spaces rather than tabs) | May 20, 2015 | ff248ca
| Fix crash in SkirtMakeUp when editing values with allowed range "value>0" | May 20, 2015 | ff248ca
| Fix multi-threading for panchromatic simulation without MPI (problem introduced May 20) | June 8, 2015 | 8545ac5
| Add classes to import AMR data using spherical coordinates | Sep 3, 2015 | d777ddd
| In FullInstrument, write down scattered dust emission flux separately (text columns in SED output files CHANGED) | Sep 3, 2015 | d777ddd
| Fix two-phase dust grid | Sep 3, 2015 | d777ddd
| Add CylindricalCavityGeometryDecorator | Sep 3, 2015 | d777ddd
| Correct rotation matrix in RotateGeometryDecorator when sin(gamma)!=0 | Sep 3, 2015 | d777ddd
| Allow anisotropic inner radius for torus (implemented for dust geometry only) | Sep 3, 2015 | d777ddd
| Merge SPH starbust capability into SPHStellarComp -- **requires ski file upgrade** | Sep 3, 2015 | d777ddd
| Allow importing velocity information for SPH particles, causing a corresponding doppler shift in the SED of each particle | Sep 3, 2015 | d777ddd
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
| Add the ThemisDustMix class implementing the Themis dust model | Dec 8, 2015 | ab8303f
| Add the SimpleOligoDustMix class with user-specified dust properties at each of the simulation's wavelengths | Dec 21, 2015 | 8ceb244
| Add an option to calculate and output the mean radiation field in every voxel for oligochromatic simulations | Dec 21, 2015 | 8ceb244
| Make some infrequently used DustSystem properties silent (meaning they don't show up in the Q&A session)  | Dec 22, 2015 | 9f8597f
| Add two silent properties to the MonteCarloSimulation class that decide when a photon package can be declared dead (the minimum weight reduction factor and the minimum number of scattering events). | Dec 22, 2015 | 9f8597f
| Add three silent properties to determine the degree of composite biasing for photon scattering and for stellar and dust emission, and set the default value for each property to 1/2. | Dec 22, 2015 | 9f8597f
| Change default values for PanDustSystem properties *selfAbsorption* and *writeISRF* to false | Dec 22, 2015 | 9f8597f
| Remove PDF documentation, because it became too unwieldy and hard to support | Dec 23, 2015 | b2b9a19 (v7.3) 