Fluidbox is a soundfont synthesizer that runs on a Raspberry Pi. It uses the Fluidsynth engine which is wrapped in a C++ application that provides user interface via 4 buttons and a TFT display.

# User interface
Fluidbox has a small screen and four buttons:
- UP - Increases selection
- DOWN - Decreases selection
- SELECT - Selects the currently highlighted option
- BACK - Steps back to previous menu

The screen shows an hierarchical menu structure. Pressing UP or DOWN moves the highlight in the list of menu options. Pressing SELECT selects the highlighted option, moving to the next page if appropriate. Pressing BACK cancels the current operation, moving to the previous page if appropriate.

Holding down the UP or DOWN buttons will trigger auto-repeat, i.e. the action will be repeated rapidly until the button is released.

Holding down the BACK button will return to the HOME screen unless on the HOME screen where it navigates to the POWER screen.

Holding down the SELECT button will silence all currently playing sounds (PANIC function).

# Software and soundfont update
At startup Fluidbox looks at the (first) USB storage device (e.g. flash memory stick) for a file called _fluidbox_ and for a file called _fluidbox.sf2_. If either is found it displays a menu offering to update the software, install the soundfont or both. Waiting for a few seconds for the countdown bar to expire or pressing the BACK button will continue to the main application. Pressing up or down will change the selection in the list and pressing SELECT button will perform the update.

# Building a fluidbox
See instructions on how to build a fluidbox [[here|building]].