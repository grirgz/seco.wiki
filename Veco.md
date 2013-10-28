# An example of workflow using Supercollider and launchpad




the main components of this project are :
- Supercollider
- Vim
- Launchpad

The workflow is organized around the concept of a grid (like the launchpad grid) :
- each column represent an instrument
- each cell in a column is a score or variation of that instrument

You can only have one cell active in a column: for example you can put a bass instrument in the first column, put melody A in first cell and melody B in second cell, so when you push the second cell, the bass instrument stop playing melody A and start playing melody B.

- If you push a cell button and the instrument is not playing, Veco will play it (eg: Pdef(~name).play)
- If you push a cell button with no score attached to it, Veco will stop the instrument (eg: Pdef(~name).stop) 







------------------------

Each project is in its own directory
- init.scd: contains things like defining project-scope functions, setting the tempo, etc
- instrument files: define the synthdef and the pdef, run at startup too
- score files: just a block of code, usually containing pdef
- data directory: contains data which is edited by gui or by launchpad, or recorded audio, so it should be saved here