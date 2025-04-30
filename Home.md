This wiki forms the core user documentation for riban modular.

# Overview
Riban modular is a virtual modular synthesiser with physical control panels that fit the Eurorack format. There are hardware panels that represent each virtual module. The panels are plugged together via a daisy-chain ribbon cable which provides power and a CAN bus for inter-communication. Modules have rotary controls, switches, LEDs, etc. that mimic and control the virtual modules. A Raspberry Pi 5 forms the core, providing the audio processing and interfacing with the hardware panels. Panels are detected automatically when connected, creating a corresponding virtual module within the virtual modular system.

# Usage
Note: All signals are digital and virtual (except audio input and output). For familiarity, we use the term _Control Value_ or _CV_, comparable to _Control Voltage_ in analogue synths. Similarly, there are no physical cables but we may refer to connections between inputs and outputs as cables.

Each panel may have input and output buttons representing audio and CV ports. By default, inputs will glow blue and outputs will glow green. (This may be changed via configuration.) Connected inputs and outputs glow brighter than unconnected inputs and outputs.

Pressing an output button will select the output, flash the light in its button and flash any connected inputs' buttons. Pressing the button again will deselect it. Similarly pressing an input button will select it and indicate any connected outputs. When an input (or output) is selected, pressing an output (or input) button will make a _cable_ connection between them. If a cable is already connected then it will be removed.

Adjusting a knob, switch, etc. will adjust the associated parameter, e.g. VCO frequency.