http://new-supercollider-mailing-lists-forums-use-these.2681727.n2.nabble.com/getting-good-results-from-Onset-td6878664.html

Unless I misunderstood, segmentation works for this sort of thing.
Cheers

(BBCut2 quark)
Simon

s=Server.default;

Segmentation(s);



// copy the array here.... This is what i get

~data = [ [ 0, 0.31480725623583, 0.025228476151824, 1 ], [ 13883, 0.22460317460317, 0.046443112194538, 3 ], [ 23788, 0.12077097505669, 0.014482478611171, 1 ], [ 29114, 0.10392290249433, 0.072195887565613, 3 ], [ 33697, 0.32426303854875, 0.041796393692493, 1 ], [ 47997, 0.23056689342404, 0.036257412284613, 1 ], [ 58165, 0.20337868480726, 0.017315231263638, 1 ], [ 67134, 0.054444444444444, 0.00027786460123025, 1 ], [ 72086, 0.12108843537415, 0.064564995467663, 2 ], [ 77426, 0.101179138322, 0.10000000149012, 1 ], [ 92136, 0.22226757369615, 0.039340011775494, 1 ], [ 101938, 0.09891156462585, 0.078074149787426, 3 ], [ 106300, 0.11344671201814, 0.046319257467985, 3 ], [ 111303, 0.33492063492063, 0.030050622299314, 1 ], [ 126073, 0.20902494331066, 0.033484898507595, 3 ], [ 135291, 0.22201814058957, 0.019175112247467, 1 ], [ 145082, 0.11049886621315, 0.10000000149012, 1 ], [ 149955, 0.10331065759637, 0.04391635581851, 1 ], [ 154511, 0.34784580498866, 0.052386984229088, 3 ], [ 169851, 0.21172335600907, 0.045482825487852, 3 ], [ 179188, 0.10909297052154, 0.0098527008667588, 3 ], [ 183999, 0.12312925170068, 0.053070869296789, 3 ], [ 189429, 0.31503401360544, 0.044393431395292, 1 ], [ 203322, 0.23213151927438, 0.054757535457611, 1 ], [ 213559, 0.21052154195011, 0.031894385814667, 1 ], [ 222843, 0.12133786848073, 0.031324461102486, 1 ], [ 228194, 0.1134693877551, 0.020363261923194, 1 ], [ 233198, 0.31226757369615, 0.046674907207489, 1 ], [ 246969, 0.2453514739229, 0.076301358640194, 1 ], [ 257789, 0.10727891156463, 0.072749108076096, 3 ], [ 262520, 0.10410430839002, 0.08509473502636, 3 ], [ 267111, 0.32979591836735, 0.04601263999939, 1 ], [ 281655, 0.22365079365079, 0.026923034340143, 3 ], [ 291518, 0.22609977324263, 0.025112424045801, 3 ] ]


// extract only the onsets
x =~data.size;
~start = Array(x);
for(0,x-1, {arg i; u = ~data[i]; ~start = ~start.add(u[0]);});
~start;















        // Prepare the buffers
        b = Buffer.alloc(s, 512);
        // Feel free to load a more interesting clip!
        // a11wlk01 is not an ideal example of musical onsets.
        d = Buffer.read(s, "/home/tytel/sc/code/drum.wav");


(
SynthDef(\playbuf, { arg out=0, sframe, eframe, buf;
		var frame, sig, dur, env;	
		dur = (BufDur.kr(buf)/BufSamples.kr(buf)) * (eframe - sframe);
		frame = Line.ar(sframe, eframe, dur,doneAction:0);
		env = EnvGen.kr(Env.linen(0.01, max(0,dur-0.03), 0.01),doneAction:2);
		sig = BufRd.ar(2, buf, frame) * env;
		Out.ar(out, sig); 
}).add

)

(
var threshes = (0.1, 0.2 .. 1);
x = {
        var sig, chain, onsets, pips;
		var frame;

        // A simple generative signal
        //sig = LPF.ar(Pulse.ar(TIRand.kr(63, 75, Impulse.kr(2)).midicps), LFNoise2.kr(0.5).exprange(100, 10000)) * Saw.ar(2).range(0, 1);
        // or, uncomment this line if you want to play the buffer in
        //sig = PlayBuf.ar(1, d, BufRateScale.kr(d), loop: 1);
		frame = Phasor.ar(0, BufRateScale.kr(d.bufnum), 0, BufFrames.kr(d.bufnum));
		sig = BufRd.ar(1, d.bufnum, frame);

        chain = FFT(b, sig);

        onsets = Onsets.kr(chain, threshes, \rcomplex);
		SendTrig.kr(onsets,0,frame);
        // Generate pips at a variety of pitches
        pips = SinOsc.ar((threshes).linexp(0, 1, 440, 3520), 0, EnvGen.kr(Env.perc(0.001, 0.1, 0.5), onsets)).mean;
        Out.ar(0, Pan2.ar(sig, -0.75, 0.2) + Pan2.ar(pips, 0.75, 1));
		//Out.ar(0, sig);
}.play;
)

(
~list = List.new;
o = OSCresponderNode(s.addr, '/tr', { |t, r, msg| 
	var frame;
	//("time:" + t).postln; msg.postln;
	frame = msg[3];
	if(~list.includes(frame).not) {
		~list.add(frame);
	}

}).add;
)
~list

~mlist = (0..(~list.size-1)).scramble;
~mlist
(
Pbind(
	\instrument, \playbuf,
	\index, Pseq(~mlist),
	\sframe, Pindex(~list, Pkey(\index)),
	\eframe, Pindex(~list ++ [d.numFrames], Pkey(\index)+1),
	\buf, d,
	//\dur,Pseq([1,4,2,1]/10,inf)
	\dur, 0.2

).play;
)
