`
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
`