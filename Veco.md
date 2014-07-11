# An example of workflow using Supercollider and launchpad

The main components of this project are :
- Supercollider
- Vim (compatible SC-IDE too)
- Launchpad (a GUI is available to emulate it if you don't own a launchpad but less convenient of course)

The workflow is organized around the concept of a grid (like the launchpad grid) :
- each column represent an instrument
- each cell in a column is a score or variation of that instrument

You can only have one cell active in a column: for example you can put a bass instrument in the first column, put melody A in first cell and melody B in second cell, so when you push the second cell, the bass instrument stop playing melody A and start playing melody B.

- If you push a cell button and the instrument is not playing, Veco will play it (eg: Pdef(~name).play)
- If you push a cell button with no score attached to it, Veco will stop the instrument (eg: Pdef(~name).stop)
- If you push a cell button which is already playing, depending on the current mode, Veco will stop it or run it again

## Installation

Decompress the seco tarball (or git clone) into your extension directory.
Decompress the exemple project folder tarball into a directory of your choice.

You need two folders :
- a project root folder (Veco.user_path)
- a sample root folder (BufDef Default to sound folder of supercollider)

## Features

- Edit mode: push a cell button and the text editor open the associated file
- Step sequencer mode: grid allow to edit the steps of the score/cell
- Mixer mode: a mode where you can start/stop instruments, execute instrument file, open instrument file, mute pattern and fade-out the instrument
- Copy/paste: you can copy and paste
 - a cell
 - a row
 - a column
 - the playing cells
 - copy and paste across different projects
- the virtual grid is 64*64 cells (so 64 instruments and 64 scores for each instrument), so you can move the view up/down/left/right
 - holding the mixer button and pushing the cell in column 2 row 3 move the view to row 24 column 16
- a GUI to show sliders corresponding to volume of each instrument
- vim keyboard shortcuts to easily edit instruments/scores files
- scores objects (Sdef) which allow
 - recording live audio
 - recording MIDI (soon with a piano roll GUI editor)
 - presets for Ndef and Pdef with GUI editor and morphing (also handling envs and arrays arguments)
 - (soon) a custom curve/enveloppe editor
- a framework for using CC MIDI controllers (assigning CC for each track or score)
- a matrix editor for assigning FX to tracks
- lot of others little features =)

## Vim

Why use the Vim editor ? Because it can be controlled from Supercollider (vim server mode), to open files, insert text, etc. (note: now the IDE can be used too)

I also implemented the following keyboard shortcuts
- F9 + letter: open the instrument file corresponding to letter (4 rows on the keyboard, 8 key by row, so you can access to 32 instruments)
- F11 + letter: same thing, but for opening scores of the current instrument
- F11 + 0: open the instrument of the current score
- F4 + letter: can execute several conveniants macros:
 - j: connect MIDI controllers, ardour, etc, to supercollider
 - m: show the volume mixer
 - v: show the master volume
 - l: show the levels vu-meter
 - t: show the server node-tree
 - s: show the stethoscope
 - f: show the spectrometre

Another useful feature is snippets, like TextMate, you can found them in: https://github.com/grirgz/vimrc/blob/master/UltiSnips-2.1/UltiSnips/supercollider.snippets

## Now concretely, how is it working ?

Each instrument is symply a file containing supercollider code, and is executed at the opening of the project. 

Each score/variation is also a file containing supercollider code, and is executed when pushing the associated button.

This design has 3 goals:
- Being just executed code allows a big freedom in what an instrument and a score is.
- Putting them in separate files allows them to be edited: in edit mode, you push a cell button and the code of the score/instrument appear immediately in the text editor.
- You can easily copy score to another cell to make a variation of it: it is just a file copy operation.

There is another file, the project init file, which is executed at project opening before executing the instruments files, this allow definition of global things like global functions or tempo of the project.

With this design, you are not limited to have a Synthdef/Pdef in each column, you can put a SynthDef definition in each cell of the column so you can redefine the instrument of a pattern, you can play a Ndef instead of a Pdef, you can put chords score which apply globally to every patterns, you can even show GUI or put other general useful functions.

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

Stored in 2.scd

### Example of a score file:

```
Pdef(~name +++ \pre, Pbind(
        \freq, Pseq([100,300,700,50,60,70],inf),
        \ffreq, Pseq([450,100,300,700,50,60,70]*4,inf),
));
```

Stored in 2.1.scd

Another score file:

```
Pdef(~name +++ \pre, Pbind(
        \freq, Prand([100,500],inf),
        \ffreq, Pwhite(100,1000),
));
```

Stored in 2.2.scd

When the code is executed, it symply redefine the Pdef to switch the score of the instrument, all the power come from JITLib!

The instruments are stored with filenames 1.scd, 2.scd, 3.scd, etc (first column, second column, etc)
The scores are stored as 1.1.scd (wich stands for instrument number one, score number one), 1.2.scd (instrument number 1, score number two (which is the second cell in the column).
The goal is to easily find the corresponding file from the coordinates of a cell button, and know what is edited when you see  you are editing the 5.4.scd file in the text editor.

To see what a project directory looks like: https://github.com/grirgz/seco_live/tree/master/vlive/v9

### Why using ~name ?

If you hardcode the names of Synthdefs, Pdefs, etc, when you copy your code to another cell, you have to find/replace the name everywhere. Using a variable ~name, the code is generic. When you push a cell button, Veco automatically define ~name to the value of project name + column index (eg: ~name = 'myproject-3'), then execute the code file.

When you edit a cell, ~name is also automatically defined so you can run directly code from the editor. Warning: if you then open another file without using the launchpad edit button, the ~name will still point to the previous score so the result will not be what you expect.

If you need to use several Pdef in one column, you can use `(~name ++ \a_suffix).asSymbol`, I defined the operator +++ to do the same but shorter: ~name +++ \a_suffix.

Note: there is a ~name definition at the start of the instruments files, but now it's not used anymore (the line is skipped when executing the file). Before, ~name was just the column index, but you couldn't open multiple project at the same time without the instrument overwriting themselves. So now Veco add the project name as a prefix to ~name.

## Saving, loading and dynamic score data

The goal is to have everything as simples code files in one directory. So you can read/copy/edit everything, and a simple copy of the directory make a copy of a project, or a backup.

The loading is as simple as executing the files in the directory.

There is some data which can't be typed directly in the score file, for example data edited with a GUI or a MIDI controller. This data is written as supercollider code in a subdirectory "data" and executed after loading instruments files at project opening.


The best example here is the following line found in previous code examples :

`\isRest, Veco(~name).isrest,`

This implement a step sequencer, with notes and rests. The steps are edited with the launchpad grid in a special mode, this avoid to write tedious patterns like `\amp, Pseq([1,0,0,0, 1,0,1,0],inf)` to have rhytms.

When exiting the step sequencer editor of the cell 2.1, the file 2.1.scd in the subdirectory data is written, containing the following generated string:

`Veco.save('2.1').stepseq = [ 1, 0, 1, 0, 1, 1, 1, 0 ];`

Which just set the step sequence in memory, this sequence is retrieved by `Veco('2.1').isrest` (converted to boolean of course)

## Modulators

To write modulations of arguments, I just use Ndef :
```
Ndef(~name+++\lfo1, { SinOsc.kr(2).range(100,300) });
Pdef(~name +++ \pre, Pbind(
        \freq, Pseq([100,300,700,50,60,70],inf),
        \ffreq, Ndef(~name+++\lfo1),
));
```

## Effects

To have effects, I need to define busses, but if i write something like this in my instrument file:
~mybus = Bus.audio(s, 2)
Each time the instrument file is executed, a new bus will be created, and if two instruments want to define their own bus, the variables names will clash (overwriting)

So i written a class named BusDef, which works like Pdef

BusDef(~name, \audio, 2); // type \audio or \control, 2 channels

If you run it multiple times, it doesn't re-allocate a bus and just return the first one.

Now you can write 

\out, BusDef(~name)

and 

var in = In.ar(BusDef(~name))

TODO: put example code here

##  Dead code

It's not very practical to always have all code in a file executed automatically, you often have experimental code, copies of old piece of codes, manually run code, etc

So if you put 

// END

in a instrument/score file, anything after this line will be ignored when the file is executed.

## Samples and buffers

It allow to allocate a buffer from a sound file, with a Pdef naming style. It doesn't re-allocate a buffer if the sound file is already loaded in another buffer

BufDef(~name, "/my/cool/sample.wav"); // path can be relative to BufDef.root
\bufnum, BufDef(~name) 

## Copy and paste

"mixer + launcher1" mean: hold the mixer button and push the first button in the last column (round buttons)

shortcuts:
- mixer + launcher1 : copy
- mixer + launcher2 : paste
- mixer + launcher3 : cut
- mixer + launcher4 : link (still alpha)

example : push mixer+launcher1 (the "up" button light on to mean "copy mode"), push a cell you want to copy. push mixer+launcher2 (the "down" button light on to mean "paste mode"), push the cell where you want to paste.

If there is no instrument in the column where you paste the score, it will also be copy/pasted.

### Copy row:
If you push a launcher button instead of a cell, the whole row will be copied. You also select the row where you want to paste with a launcher button

### Copy column
Enter in mixer mode, then push mixer+launcher1, then push any cell, it will copy the whole column.

### Copy playing scores
push mixer+launcher1, all the playing scores will be copied automatically, then push mixer+launcher2 and push a launcher button to paste the copied cells as a row.

Note: you can copy/paste from one project to another.

## Mixer

The mixer allow to change the volume of the tracks in real time, and also send the track output to channel effects with a "send fx" control.

If you add `Veco(~name).make_mixer` in the instrument file, when you play a score, a Ndef will be automatically run. It allow to control the volume of the track with a slider, and to also control the "send fx" amount.

You should set your synth output bus to this Ndef (the bus is `BusDef(~name+++\mixer)`). This can be easily done by chaining your pattern to `Veco(~name).mixer` : 

`
(
if(Pdef(~name +++ \pre).source.isNil) { Pdef(~name +++ \pre, Pbind()) };
Pdef(~name, Pdef(~name +++ \pre) <> Pbind(
    \instrument, \oscsampler,
    \bufnum, BufDef(\moeten),
    \bufnum, BufDef(\woodshop),
    \degree, Pseq([0],inf),
    \isRest, Veco(~name).isrest,
    \dur, 1/8,
    \amp, 0.21 * Pkey(\amp),
) <> Veco(~name).mixer)
);
`

Another value defined in `Veco(~name).mixer` is the \amp, which can also be controlled using the mixer GUI.