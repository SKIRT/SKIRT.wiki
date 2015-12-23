This page lists the changes to SKIRT between version 7.2 (January 7, 2015) and version 7.3 (December 23, 2015), in chronological order.

|Feature | Date committed | Commit hash
|:-------|:-----|:------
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
| Add two new properties to the MonteCarloSimulation class that decide when a photon package can be declared dead. The minimum weight reduction factor specifies that a photon package needs to have reduced its weight by a certain factor. We can also require that a photon package experiences a number of scattering events. | Sep 3, 2015 | git 547-d777ddd
| Merge SPH starbust capability into SPHStellarComp -- **requires ski file upgrade** | Sep 3, 2015 | git 547-d777ddd
| Allow importing velocity information for SPH particles, causing a corresponding doppler shift in the SED of each particle | Sep 3, 2015 | git 547-d777ddd
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
|  |  | git
| Change default values for PanDustSystem properties *selfAbsorption* and *writeISRF* to false | Dec 22, 2015 | git 9f8597f
| Remove PDF documentation, because it became to unwieldy and hard to support | Dec 23, 2015 | v7.3 (git b2b9a19) 
