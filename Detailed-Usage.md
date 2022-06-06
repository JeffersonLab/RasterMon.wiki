# Detailed Usage of RasterMon

This page goes into more details for the use of RasterMon. It repeats some of the information in the Quick guide 
on the home page of the wiki.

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
  * Specify a config file, such as `RasterMon/RMConfig.C` to configure tabs and histograms. See below in the Config section.
* --inputfiles arg
  * The `--inputfiles` option adds input files to the list of input files to run through. Note that this argument is implicit, so you can leave it off and just provide the list of input files after all other arguments.
* --help
  * Get a quick list with help for the options. This will also show the version of RasterMon, the compiler version that was used to compile it and the ROOT version it was linked with. It will also state whether the code was linked with the elog library, or (more likely) whether it uses the `logentry` command line program to make log entries.

## Running RasterMon

Once you have the GUI running, you will find a set of tabs at the top of the screen where you can select
the different sets of histograms.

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

The "scope" tab shows the time evolution of the raster signals. If you "pause"
or "stop" the program, each of the windows can be zoomed, or logy can be changed, just as with any other
ROOT histogram in a canvas.

The bottom of the screen has a row of buttons. Hover-over will show you what they do if it isn't clear already.
Here you will also find the "config" button. This brings up a configuration dialog panel
where you can control various aspects of the code. All changes on this panel will go in effect immediately.

A control of note here is the "Window Refresh Rate", usually set for 1 second, which is the update time for
the histograms. A higher number means less frequent updates. Too low a setting and your window manager will no
longer be able to keep up.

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

## Making Logbook Entries

***Section too be expanded upon.***

You can make a logbook entry by pushing the "Log Entry" button. RasterMon will then put a PNG file for each tab in
the directory `/home/clasrun/raster`, and open a dialog where you can add a message to be put into the logbook.
The default logbook is HBLog. You can also choose ELog or both. The `Email notify` entry is optional. When you
press `ok` the logbook entry will be made with the images of the tabs as attachments. If you press `cancel`, the
logbook entry will *not* be made, but the PNG files will still remain in the `/home/clasrun/raster`, permitting
you to email them, or put them in the logbook by hand.

## Command Line Debug Output

There will be some information that gets printed in the terminal where you start RasterMon. Some of this is debugging
information, some of this is information from the ROOT subsystem.

One of these ROOT information messages is:

```   Error in <THistPainter::PaintInit>: Cannot set Y axis to log scale```

You can safely ignore this message. It is caused by trying to draw an empty histogram with Log-Y scale. The histogram
