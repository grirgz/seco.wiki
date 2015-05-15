Say you want to control the \freq parameter of a Ndef using a GUI Knob:

(
Ndef(\mysynth, { arg freq=200;
  SinOsc.ar(freq) ! 2;
}).play;
)

We will now write a function which build a GUI. In this function, we create a window, a knob, a layout to contain the knob (because you will quickly want to display more than one knob in your GUI), and a ControlSpec to convert values from GUI to real values used by the Ndef.

Then we initialize the knob to the current value of the Ndef parameter \freq

Finally we assign an action to the knob: it's the function executed each time you move the Knob. The first argument of this action function is the knob view, you can use it to retrieve the value of the knob. With this value, you can set the Ndef parameter.

(
~make_gui = {
  var win, layout, knob, spec;
  win = Window.new;
  knob = Knob.new;
  layout = HLayout.new;
  spec = ControlSpec(20,20000, \exp);

  // initialization
  knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );

  // updating
  knob.action = { arg view;
    "the knob is moved!".postln;
    Ndef(\mysynth).set(\freq, spec.map(view.value))
  };

  layout.add(knob);
  win.layout = layout;
  win.front;
};
~make_gui.(); // run the function to show the GUI
)

Now let's talk about the ControlSpec object. the majority of GUI objects works with a value ranging from 0 to 1. You need to convert it to the desired range, in this case, the frequency range (20 to 20000). It's exactly the job of the ControlSpec object.

~spec = ControlSpec(20,20000, \exp);
~spec.map(0.3); // map a value 0..1 to a value 20..20000
~spec.unmap(3000); // inverse operation

Now, let's control the Ndef \freq with a MIDI knob:

MIDIDef(\mycontroller, { arg val;
  var spec = ControlSpec(20,20000, \exp);
  Ndef(\mysynth).set(\freq, spec.map(val))
})

The MIDIdef object take the same kind of function than Knob.action.

When controlling the Ndef \freq with your MIDI knob, you will notice a problem: the GUI Knob is not updated accordingly. There is a missing part in our code. The naive approach is to add a line in the MIDIdef which will update the GUI Knob at the same time. But soon you will notice that you have the same problem if you change the \freq using the code or even with another GUI.

The .action method and the MIDIdef propagate the change to the Ndef, but there is no code to do the opposite: update the GUI Knob (or MIDI controller if it can display value) when the Ndef \freq change.

To do this, there is two different ways:
- each time the \freq is changed, update the GUI Knob (synchronous method)
- every second, read the \freq value and update the GUI Knob (poll method)

Syncronous method

Each time a Ndef parameter is set, Ndef send a signal to every object registered so this object can run arbitrary code (in our case, update the GUI Knob). The registration is done using a SimpleController object:
(
~make_gui = {
  var win, layout, knob, spec;
  var sc;
  win = Window.new;
  knob = Knob.new;
  layout = HLayout.new;
  spec = ControlSpec(20,20000, \exp);

  // initialization
  knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );

  // updating the model
  knob.action = { arg view;
    "the knob is moved!".postln;
    Ndef(\mysynth).set(\freq, spec.map(view.value))
  };

  // updating the view
  sc = SimpleController(knob);
  sc.put(\set, { arg val;
    if(knob.isClosed) {
      // when view is closed, we need to remove the SimpleController, because the knob doesn't 
      // exist anymore and it will cause an error
      sc.remove;
    } {
      knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );
    }
  };

  layout.add(knob);
  win.layout = layout;
  win.front;
};
~make_gui.(); // run the function to show the GUI
)

You can run this code several time to have several windows and see that each time we move a knob, the others knobs are updated.

The benefit of the syncronous method is that you see each change in real-time, but the drawback is if you have a lot of change, there will be a CPU peak. The need to remove the SimpleController at the right time to avoid errors is also a common source of difficulties. 

Another problem could be that the parameter you want to control don't send a signal when changed, for instance, the Bus object, in this case you have no way to use this method apart for sending a signal yourself each time you set the bus value.

Poll method

SkipJack is an object which will run a function periodically, even if we hit Cmd-Period (as you see, the name is not well chosen). 

(
~make_gui = {
  var win, layout, knob, spec;
  var sc;
  win = Window.new;
  knob = Knob.new;
  layout = HLayout.new;
  spec = ControlSpec(20,20000, \exp);

  // initialization
  knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );

  // updating the model
  knob.action = { arg view;
    "the knob is moved!".postln;
    Ndef(\mysynth).set(\freq, spec.map(view.value))
  };

  // updating the view
  SkipJack({
    knob.value = spec.unmap( Ndef(\mysynth).get(\freq) );
  }, {
    // if this function return true, the SkipJack instance will be removed
    knob.isClosed
  };

  layout.add(knob);
  win.layout = layout;
  win.front;
};
~make_gui.(); // run the function to show the GUI
)

As you guessed, the drawbacks are the inverse of the synchronous method: the GUI updating is not smooth but it save CPU if a lot of changes are going on.

----------------------

The theory behind this is the Model-View-Controller principle. The Ndef is the model, it hold the value you want to control. The GUI or MIDI part (can also be OSC, HID or whatever ways to control and view the value) is the view. And the controller is the methods we have seen to update the model when the view is changed (.action) or to update all the views when the model is changed (SimpleController or SkipJack)

--------------------- Param

As you see, this is a lot of work just to control a parameter. If you have lot of parameters to control from several different models (Ndef, Pdef, Synth, Bus, variables), it will take you a lot of effort to write it. But the real difficulty is to write a system generic enough to avoid rewriting all time the same code just because you want to control another Ndef or use a different GUI. 

That's why I've written the Param quark. Let's see this again using Param :

(
Ndef(\mysynth, { arg freq=200;
  SinOsc.ar(freq) ! 2;
}).play;
)

Now we create a Param object which is simply a reference to the parameter we want to control.

~p = Param( Ndef(\mysynth), \freq, ControlSpec(20, 20000, \exp) );

Now let's write a GUI:

(
~make_gui = { arg param; // take a Param in argument
  var win, layout, knob, spec;
  win = Window.new;
  knob = Knob.new;
  layout = HLayout.new;

  knob.mapParam(param); // connect the knob to a parameter

  layout.add(knob);
  win.layout = layout;
  win.front;
};
~make_gui.(~param); // this GUI can control every parameter we want
)

As you can see, the code is not so smaller, but that's because we always need to create windows and layouts. The code used to connect the knob and the Ndef parameter is now just one line. And as a bonus, your GUI is now generic and can control every parameter we want :

~make_gui.( Param( Ndef(\mysynth), \amp, ControlSpec(0,1) ); // now control the amplitude

Let's control it with MIDI:

MIDIMap(\k1, ~param); // you should first define \k1 to be your first MIDI knob in your startup file


What you have learned in this tutorial is still necessary because a GUI don't just control parameters, there will always be a case not covered by Param quark when you will need to write your custom .action function and SimpleController/SkipJack objects. But now with Param, you have a quick and elegant way to cover 90% of your GUI and MIDI writing needs.