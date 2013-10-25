# An example of workflow using Supercollider and launchpad

Each project is in its own directory
- init.scd: contains things like defining project-scope functions, setting the tempo, etc
- instrument files: define the synthdef and the pdef, run at startup too
- score files: just a block of code, usually containing pdef
- data directory: contains data which is edited by gui or by launchpad, or recorded audio, so it should be saved here