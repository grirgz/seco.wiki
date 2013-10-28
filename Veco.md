# An example of workflow using Supercollider and launchpad

The main components of this project are :
- Supercollider
- Vim
- Launchpad

The workflow is organized around the concept of a grid (like the launchpad grid) :
- each column represent an instrument
- each cell in a column is a score or variation of that instrument

You can only have one cell active in a column: for example you can put a bass instrument in the first column, put melody A in first cell and melody B in second cell, so when you push the second cell, the bass instrument stop playing melody A and start playing melody B.

- If you push a cell button and the instrument is not playing, Veco will play it (eg: Pdef(~name).play)
- If you push a cell button with no score attached to it, Veco will stop the instrument (eg: Pdef(~name).stop) 

## Now concretely, how is it working ?

Each instrument is symply a file containing supercollider code, and is executed at the opening of the project. 

Each score/variation is also a file containing supercollider code, and is executed when pushing the associated button.

This design has 3 goals:
- Being just executed code allows a big freedom in what an instrument and a score is.
- Putting them in separate files allows them to be edited: in edit mode, you push a cell button and the code of the score/instrument appear immediately in the text editor.
- You can easily copy score to another cell the make variation of it: it is just a file copy operation.

There is another file, the project init file, which is executed at project opening before executing the instruments files, this allow definition of global things like global functions or tempo of the project.

### Exemple of instrument file:

If you can put anything in instrument and score, for the moment i keep the simple schema :
- the instrument file contains a synthdef and a basic Pdef, this Pdef contains another chained Pdef which is defined in scores files
- the scores files contains redefinitions of the Pdef.

```
~name = \2;

(
SynthDef(~name, { arg out=0, amp=0.1, gate=1, pan=0, spread=0.8, freq=200, doneAction=2, index=0.8, rfreq=100, ffreq=300, rq=0.1;
        var sig, sig1, sig2, sig3;
        var rfreqtab, ross;

        rfreqtab = \rfreqtab.kr([0.1,1,1.1,2,3,4,9]);
        ross = RosslerL.ar(freq:rfreq*rfreqtab, a: 0.2, b: 7.2 * rfreqtab, c: 0.7 * rfreqtab, h: 0.25, xi: 1.1, yi: 0, zi: 0);
        ross.debug("ross");
        ffreq = SinOsc.ar(Lag.ar(ross))*ffreq*index+ffreq;
        freq = SinOsc.ar(Lag.ar(ross))*freq*index+freq;
        sig = LFSaw.ar(freq);
        sig = RLPF.ar(sig, ffreq, rq);
        sig = sig.flatten;
        sig = sig * EnvGen.ar(\adsr.kr(Env.adsr(0.01,0.1,0.8,0.1)),gate,doneAction:doneAction);
        sig.debug("sig1");
        sig = Splay.ar(sig, spread, amp, pan);
        sig.debug("sig");
        Out.ar(out, sig);
 }).add;
 );

 (
 if(Pdef(~name +++ \pre).source.isNil) { Pdef(~name +++ \pre, Pbind()) };
 Pdef(~name, Pdef(~name +++ \pre) <> Pbind(
        \instrument, ~name,
        \degree, Pseq([0],inf),
        \isRest, Veco(~name).isrest,
        \sustain, 1,
        \dur, 1/2,
        \amp, 0.1
 ))
 );

```





------------------------

Each project is in its own directory
- init.scd: contains things like defining project-scope functions, setting the tempo, etc
- instrument files: define the synthdef and the pdef, run at startup too
- score files: just a block of code, usually containing pdef
- data directory: contains data which is edited by gui or by launchpad, or recorded audio, so it should be saved here