Sometimes the addition of a new feature to SKIRT causes a change in the structure of the ski files used to configure simulations. When that happens, the new SKIRT version will produce an error message when you attempt to run an incompatible ski file. You have two options (other than reverting to an older SKIRT version):
 - recreate the desired ski file by going through the Q&A session all over again.
 - use the automated upgrade procedure provided in PTS (Python Toolkit for SKIRT).

The first option may be acceptable if you have only a couple rather simple ski files. In all other cases, you should consider using the automated upgrade procedure. If might even be worth the time to install PTS! Proceed as follows:

 - install PTS (or upgrade to the GitHub version) if you haven't already done so, following the instructions in [the PTS installation guide](http://www.skirt.ugent.be/pts/_installation_guide.html).
 - update to the latest version of the PTS source code by executing `git pull` in the `~/PTS/git` directory; this is important to ensure that your PTS source code includes the upgrade procedure for the recent changes to the ski file format.
 - go to the directory that holds your ski file(s) and enter "pts upgrade"; see the section "upgrading ski files" in the [PTS user's guide](http://www.skirt.ugent.be/pts/_users_guide.html).
