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
When first started Fluidbox enters _performance mode_. The last selected _preset_ is selected with an instrument / sound assigned to each MIDI channel (1-16). A list of available _presets_ is displayed with the currently selected one highlighted.
Any number of MIDI controllers (keyboards, sequencers, etc.) may be connected and all will control Fluidbox.
Sending MIDI messages such as sustain, pitchbend, program change, etc. will affect the corresponding instrument, based on MIDI channel.
Pressing the UP and DOWN buttons will select each _preset_ from the list.
Note: If a _preset_ uses a different soundfont there may be a delay whilst the new soundfont is loaded. A message is displayed during this operation. It is advised that a soundfont change be avoided during performance unless there is sufficient pause. It is further advised that a single soundfont be crafted with all required instruments / sounds for a while performance to avoid switching soundfont delays, however the larger the soundfont, the longer the load time and there may be a maximum optimal size.
If any changes have been made since startup or last save, a '*' is prefixed to the modified preset and to the titlebar.

# Turning Off
It should be okay to remove power from the Fluidbox but it is advised to use the POWER menu to ensure proper closedown.
Press and hold the BACK button until the PERFORMANCE screen shows then press and hold BACK button again until the POWER menu shows. Select an option to shutdown or restart either saving or discarding any changes. Wait a few seconds after the screen goes black before removing power.

# Menus

Pressing the ENTER button from the PERFORMANCE screen will navigate to the EDIT menu. UP and DOWN buttons allow highlighting of menu options, ENTER selects the menu option and BACK navigates to the previous menu or screen. To return to PERFORMANCE screen at any point, press and hold the BACK button.

# Mixer
The mixer allows adjustment of the overall volume and individual level of each instrument (MIDI channel).

![mixer](https://user-images.githubusercontent.com/3158323/72662254-e07b8080-39dc-11ea-8a38-8f1e8f4f019f.png)

The current levels are indicated by vertical bars (faders). The currently selected fader is identified by a coloured bar below the fader. UP and DOWN buttons adjust the level of the selected fader. LEFT and RIGHT change which fader is selected.
The name of the channel / instrument is shown on the fader strip and in the title bar when selected.
A red horizontal bar below each fader indicates MIDI note-on activity. The bar is longer when more notes are being held.

# Effects
Fluidsynth has reverb and chorus effects. These are only available if the soundfont includes them. The EFFECTS menu allow each of these effects to be enabled or disabled and each of the effects' parameters to be adjusted.

# Edit Preset
This menu allows modification of the current _preset_. It has three options:

## Name
Use the LEFT and RIGHT buttons to select a character within the name to adjust. Use the UP and DOWN buttons to change the character.
## Soundfont
A list of available soundfonts is displayed. Use the UP and DOWN buttons to highlight from the list of available soundfonts. Use the ENTER button to select a soundfont.

## Program
A list of the 16 MIDI channels is displayed with the currently assigned instrument / sound for each channel. Use the UP and DOWN buttons to highlight the channel to adjust. Use the ENTER button to select the channel.
### Program select
A list of all instruments / sounds within the currently loaded soundfont is displayed. Use the UP and DOWN buttons to select the instrument / sound. Note: The new instrument / sound is selected as soon as it is highlighted. ENTER is not required to assert the change. This allows fast preview of each sound. Press BACK or ENTER to return to previous menu.

# Save
Press ENTER to save the current _preset_. You are returned to _performance mode_.

# New preset
Press ENTER to create a new _preset_. You are returned to _performance mode_.

# Copy preset
Press ENTER to create a new _preset_ based on the currently selected _preset_. You are returned to _performance mode_.

# Delete preset
Press ENTER to delete the current _preset_. A confirmation screen is shown. Press ENTER to delete (you are returned to _performance mode_) or CANCEL to abort.

# Configuration
Press ENTER to open the configuration menu. Configuration menu has the following options:

# Manage soundfonts
## Copy from USB
A list of soundfonts on the (first) USB storage device is shown. Use UP and DOWN buttons to highlight a soundfont. Press ENTER to copy highlighted soundfont to Fluidbox. A progress bar displays. There is a short delay after copying whilst file is _flushed_. This is indicated by text appearing in the progress bar.

## Delete
A list of soundfonts on the Fluidbox are displayed. Use UP and DOWN buttons to highlight a soundfont. Press ENTER to delete the highlighted soundfont from Fluidbox. A confirmation screen is shown. Press ENTER to delete (you are returned to _performance mode_) or CANCEL to abort.

# Backup
Press ENTER to make a backup of the current configuration (presets, mixer levels, etc.) to the (first) USB storage device. A file is created called _fluidbox.config_. You are returned to _performance mode_.

# Restore
Press ENTER to restore a backup (presets, mixer levels, etc.) from the (first) USB storage device. You are returned to _performance mode_.

# Reload config
Press ENTER to discard any changes made since startup or last save.

# Power
- Save and power off
- Save and restart
- Power off
- Restart
- Restart app only

# Screen brightness
Press ENTER to allow adjustment of screen brightness. Brightness may be adjusted from 5% to 100%.

# Software update
At startup Fluidbox looks at the (first) USB storage device (e.g. flash memory stick) for a file called _fluidbox_ and a file called _fluidbox.config_. If either is found it displays a menu offering to update the software, restore the backup (config) or both. Waiting for a few seconds for the countdown bar to expire or pressing the BACK button will continue to the main application. Pressing up or down will change the selection in the list and pressing SELECT button will perform the update.

# Look and feel
Fluidbox uses a custom graphical user interface which is optimised for the small, low resolution screen. Some colours may be adjusted by manually editing the configuration file. Within the [global] section are a set of parameters which have a 24-bit hexadecimal representation of the colour with most significant byte representing red component, middle byte representing green component and least significant byte representing blue component. The following elements may be adjusted:

- style_canvas: Colour of screen onto which everything else is painted
- style_title_background: Colour of the title bar at top of each screen
- style_title_text: Colour of the text within the title bar at top of each screen
- style_select_background: Colour of the bar highlighting the current entry in a list
- style_entry_text: Colour of the text in each list
- style_disabled_text: Colour of disable text in each list - used for disabled effects parameters
- style_mixer_highlight: Colour of the bar that indicates which mixer channel or preset name character is selected
- style_mixer_fader_background: Colour of the mixer channel vertical value bar
- style_mixer_fader_text: Colour of the text within the fader bar
- style_alert_canvas: Colour of the screen onto which alerts are painted
- style_alert_yes_background: Colour of the "YES" button
- style_alert_no_background: Colour of the "NO" button
- style_toast_background: Colour of pop-up messages, e.g. "Soundfont loading..."

# Building a fluidbox
See instructions on how to build a fluidbox [[here|building]].