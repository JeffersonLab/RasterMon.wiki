# Detailed Usage of RasterMon

This page goes into more details for the use of RasterMon. It repeats some of the information in the Quick guide 
on the home page of the wiki.

![Main window of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/main_window.png "Main window of RasterMon")

## Using RasterMon code at JLab

At Jlab, if you are logged into one of the counting house computers (clon systems), you can run 
the RasterMon program from a terminal by simply typing:
```shell
rastermon
```
The default is to connect to the ET ring at clondaq6, with the ET name /et/clasprod and port 11111.
You can then start the code and connect to the ET ring on a different system with:
```shell
rastermon --et --host clondaq7
```

Or you can analyze a set of files with:

```shell
rastermon /cache/clas12/rg-c/data/clas_999999/clas_999999.evio.*   # replace with proper file path.
```

This will run through the set of EVIO files you specify on the commandline. You
can also use the GUI to select files or switch the ET connection, which you find under the "file" menu.

### Command line options

You can get a quick bit of help on the command line option with ```RasterMon --help```.

Options:
* -d  --debug
  * Each additional `-d` will increase the debug level verbosity.
* -q, --quiet
  * Try to be quiet about running. This is not fully successful and will still put some info on your terminal.
* --et
  * Specify that you would like RastMon to read data from the ET ring.
* --host arg
  * Specify the host computer that will provide the ET data.
* --port arg
  * Specify the port (usually 11111) that will be used to get the ET data.
* --etname arg
  * Specify the name of the ET system to connect to. Usually `/et/clasprod`
* --config arg
  * Specify a config file, such as `RasterMon/RMConfig.C` to configure tabs and histograms. See below the [Expert Level Configuration page](https://github.com/JeffersonLab/RasterMon/wiki/Expert-Level-Configuration)
* --json arg
  * Specify which file to use for the config dialog default settings. If not specified, the default 'RasterMonConfig.json' will be used from the current directory, or the home directory. See the [config panel section](https://github.com/JeffersonLab/RasterMon/wiki/Detailed-Usage#the-configuration-panel).
* --inputfiles arg
  * The `--inputfiles` option adds input files to the list of input files to run through. Note that this argument is implicit, so you can leave it off and just provide the list of input files after all other arguments.
* --help
  * Get a quick list with help for the options. This will also show the version of RasterMon, the compiler version that was used to compile it and the ROOT version it was linked with. It will also state whether the code was linked with the elog library, or (more likely) whether it uses the `logentry` command line program to make log entries.

## Running RasterMon

Once you have the GUI running, you will find a set of tabs at the top of the screen where you can select
the different sets of histograms.

Note that for any of the histograms or graphs, you can use the normal ROOT right click (control-click) 
on the canvas or axis to zoom or set a log or linear y scale. This is a lot easier to do if you pause
the updating of the display first, or stop the processing of data temporarily.

### "Raster" Tab

The histograms in the "Raster" tab are, going clockwise, the x, x vs y, y position of the beam,
plus instantaneous radius of the circle the beam describes. The quantities are derived from the
raw ADC values, which are converted to beam position using the calibration constants that are set
in the config panel.
These histograms show the data for all the events, and as a result will show enhancements in areas
where the beam hits more dense regions in the target, such as the rim or during calibration, the 
calibration wires.

### "RasterPulser" Tab

The histograms in the "RasterPulser" tab are the same as those in the "Raster" tab, except that
they are cut on the pulser bit in the trigger. The result of this cut should be that there is no 
variation in the number of events due to beam interactions with any part of the target, and thus
it will not show if the beam is too large. It *does* show if the pattern of the beam is correct.

## "Scope" Tab
The "scope" tab shows the time evolution of the raw raster signals, similar to what you would see
on an oscilloscope. If you "pause" or "stop" RasterMon, the window can be zoomed. The *depth*, or the 
number of events, of the scope graph can be controlled in the `config` dialog panel with the 
"Scope event buffer depth" setting.

Note that the scope tab is not cleared with the "auto clear" timer, but it *is* reset and cleared if you
push the "Clear" button or "Clear All" button.

![Scope Tab of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/scope_tab.png "Scope Tab of RasterMon")


## "Helicity" Tab

This tab shows the state of the beam helicity, similar to mon12, except with a much higher rate of data. 

## "Trigger" Tab

This tab shows the main trigger bits for the data. Each bar on the x axis represent a single bit, from bit 0 to 
bit 32. If an event has two bits set, then both columns for these bits will be increased by one for that event. 
The top histogram has all the events in blue, and the events with bit31, the pulser or random data, in red. That
red histogram is repeated in the bottom histogram to emphasize the y-scale, since bit31 has much less data coming
in.

![Trigger Tab of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/trigger_tab.png "Trigger Tab of RasterMon")


# Control buttons

![Control Bar of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/control_bar_edit.png "Control Area of RasterMon")

The bottom of the screen has a row of buttons to control the program and provides some information on the
program state, see the annotated image above. A "hover-over", shown for the pause button,
will show you what they do if it isn't clear already. 


## Making Logbook Entries

You can make a logbook entry by pushing the "Log Entry" button. RasterMon will then put a PNG file for each tab in
the directory `/home/clasrun/raster`, and open a dialog where you can add a message to be put into the logbook.
The default logbook is HBLog. You can also choose ELog or both. The `Email notify` entry is optional. Here you
can add the email address of anyone you want to alert about this logbook entry. The "Tag(s)" are currently
limited to "beamline". Tags are restricted by the CC ops logbook people, and there is no tag for raster. 

Please edit the main area to add information about the run and why you are making this log entry.

When you press `ok` the logbook entry will be made with the images of the tabs as attachments. 
If you press `cancel`, the  logbook entry will *not* be made, but the PNG files will still remain 
in the `/home/clasrun/raster`, permitting  you to email them, or put them in the logbook by hand.

![Log Entry of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/logbook_entry.png "Log Entry of RasterMon")

# The Configuration Panel

<img alt="Config Dialog of RasterMon" height="700" src="https://github.com/JeffersonLab/RasterMon/wiki/images/config_dialog.png" title="Config Dialog of RasterMon" width="600"/>

In the control buttons area you will also find a "config" button. This brings up a configuration dialog panel
where you can control various aspects of the code. **All changes on this panel will go in effect immediately.**

At the top area of this panel you will find some controls to change the verbosity of the code. This can be 
left alone unless you are trying to debug some issue.

Below the debug area is the "Window Refresh Rate", which is usually set for 1 second. This setting 
controls the the update time for updating the histograms and scope graphs. 
A higher number means less frequent updates. Too low a setting and your window manager will no
longer be able to keep up, which may cause problems and can cause a crash.

The other control of note is the "Auto clear rate". This is the time in seconds between all the histograms being
cleared automatically. The reason for this is that after a long time you can no longer tell if the raster is working
properly. The checkbox shows whether auto clear is on (checked) or off (not checked). The number box that follows
is the amount of time in seconds between clears.

The third numeric control "Scope event buffer depth" in the config panel sets the number of events that are
in the circular buffer for the "Scope" tab. Setting a higher number will give you a longer period of data,
but it will also significantly  slow down the window updating, since ROOT needs to re-draw the full graph
at each update. Too large a number may bog down your window manager, so don't go too high.

Finally, at the bottom you can change the conversion from RAW FADC250 values to the interpreted values for the
histograms in the "Raster" tab. Do not change these if you do not know what you are doing. This is part of the
calibration of the raster program.

The last row of buttons are "Load", "Save" and "Close". The "Load" button will re-load the values that were last saved
to the RasterMonConfig.json file, or were loaded from this file at startup. (You can change the file used with
a command line option.). The "Save" button will save the state of the configure dialog to this file. And "Close" 
does what you expect, it closes the dialog panel.

## Command Line Debug Output

There will be some information that gets printed in the terminal where you start RasterMon. Some of this is debugging
information, some of this is information from the ROOT subsystem.

One of these ROOT information messages is:

```   Error in <THistPainter::PaintInit>: Cannot set Y axis to log scale```

You can safely ignore this message. It is caused by trying to draw an empty histogram with Log-Y scale. The histogram
