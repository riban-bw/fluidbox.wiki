Fluidbox is a soundfont synthesizer that runs on a Raspberry Pi. It uses the Fluidsynth engine which is wrapped in a C++ application that provides user interface via 4 buttons and a TFT display.

# User interface
Fluidbox has a small screen and four buttons:
- UP
- DOWN
- SELECT
- BACK

The screen shows an hierarchical menu structure. Pressing UP or DOWN moves the highlight in the list of menu options. Pressing SELECT selects the highlighted option, moving to the next page if appropriate. Pressing BACK cancels the current operation, moving to the previous page if appropriate.

Holding down the UP or DOWN buttons will trigger auto-repeat, i.e. the action will be repeated rapidly until the button is released.

Holding down the BACK button will return to the HOME screen.  Holding down the BACK button whilst on the HOME screen navigates to the POWER screen, allowing shutdown or restart.

Holding down the SELECT button will silence all currently playing sounds (PANIC function).

# Performance Mode
When first started Fluidbox enters _performsncd mode_. The last selected _preset_ is selected with an instrument / sound assigned to each MIDI channel (1-16). A list of available _presets_ is displayed with the currently selected one highlighted.
Any number of MIDI controllers (keyboards, sequencers, etc.) may be connected and all will control Fluidbox.
Sending MIDI messages such as sustain, pitchbend, program change, etc. will affect the corresponding instrument, based on MIDI channel.
Pressing the UP and DOWN buttons will select each _preset_ from the list.
Note: If a _preset_ uses a different soundfont there may be a delay whilst the new soundfont is loaded. A message is displayed during this operation. It is advised that a soundfont change be avoided during performance unless there is sufficient pause. It is further advised that a single soundfont be crafted with all required instruments / sounds for a while performance to avoid switching soundfont delays, however the larger the soundfont, the longer the load time and there may be a maximum optimal size.

# Turning Off
It should be okay to remove power from the Fluidbox but it is advised to use the POWER menu to ensure proper closedown.
Press and hold the BACK button until the PERFORMANCE screen shows then press and hold BACK button again until the POWER menu shows. Select an option to shutdown or restart either saving or discarding any changes. Wait a few seconds after the screen goes black before removing power.

# Menus

Pressing the ENTER button from the PERFORMANCE screen will navigate to the EDIT menu. UP and DOWN buttons allow highlighting of menu options, ENTER selects the menu option and BACK navigates to the previous menu or screen. To return to PERFORMANCE screen at any point, press and hold the BACK button.

# Mixer
The mixer allows adjustment of the overall volume and individual level of each instrument (MIDI channel). The current levels are indicated by vertical bars (faders). The currently selected fader is identified by a coloured bar below the fader. UP and DOWN buttons adjust the level of the selected fader. LEFT and RIGHT change which fader is selected.
The name of the channel / instrument is shown on the fader strip and in the title bar when selected.
A red horizontal bar below each fader indicates MIDI note-on activity. The bar is longer when more notes are being held.

# Effects

# Edit Preset
This menu allows modification of the current _preset_. It has three options:

## Name
## Soundfont
## Program

# Software update
At startup Fluidbox looks at the (first) USB storage device (e.g. flash memory stick) for a file called _fluidbox_ and a file called _fluidbox.config_. If either is found it displays a menu offering to update the software, restore the backup (config) or both. Waiting for a few seconds for the countdown bar to expire or pressing the BACK button will continue to the main application. Pressing up or down will change the selection in the list and pressing SELECT button will perform the update.

# Building a fluidbox
See instructions on how to build a fluidbox [[here|building]].