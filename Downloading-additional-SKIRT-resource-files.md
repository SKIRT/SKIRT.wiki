As a general rule, the SKIRT code repository includes the resource data files used by any of its classes. However, in some cases, the size of the file(s) prohibits including the resource in the code repository. For example, the files specifying the optical dust properties with support for polarization (i.e. the scattering matrix coefficients) are about 250 MB each.

Use the following procedure to download these additional "external" resources from the SKIRT web site.

- In a Terminal shell window, change to your SKIRT/git directory:

        cd ~/SKIRT/git

- Execute the "downloadextdat.sh" bash shell script:

        ./downloadextdat.sh

The resource files will be download and placed in the SKIRT/extdat directory next to your SKIRT/git directory.
