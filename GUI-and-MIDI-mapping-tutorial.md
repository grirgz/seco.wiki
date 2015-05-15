to control something with a GUI, you need :
- the model (Ndef, Pdef, a variable, etc)
- the view (a GUI object like a Knob or a Slider)
- the controller :
  - a method to update the view when the model change
  - a method to change the model when acting on the view

practically:

say you want to control a Ndef parameter with a Knob:

(
Ndef(\mysynth, { arg freq=200;
  SinOsc.ar(freq) ! 2;
}).play;
)

We can write a function which build a GUI. The important part here is the action method, it's the function executed each time you move the Knob. The first argument is the knob view, you can use it to retrieve the value of the knob. With this value, you can set the Ndef parameter.

(
~make_gui = {
  var win, layout, knob, spec;
  win = Window.new;
  knob = Knob.new;
  spec = ControlSpec(20,20000, \exp);

  // initialization
  knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );

  // updating
  knob.action = { arg view;
    "the knob is moved!".postln;
    Ndef(\mysynth).set(\freq, spec.map(view.value))
  };

  layout = HLayout.new(knob);
  win.layout = layout;
  win.front;
}
)

Now let's talk about the ControlSpec object. the majority of GUI objects works with a value ranging from 0 to 1. You need to convert it to the desired range, in this case, the frequency range (20 to 20000). It's exactly the job of the Spec object.

~spec = ControlSpec(20,20000, \exp);
~spec.map(0.3); // map a value 0..1 to a value 20..20000
~spec.unmap(3000); // inverse operation