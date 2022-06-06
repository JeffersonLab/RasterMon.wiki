# RasterMon
This is the documentation for the RasterMon program that monitors the status of the 
Raster for CLAS12 in HallB. The code is fairly flexible and can in principle be used
to monitor other items in the EVIO data stream. The code is developed in such a 
manner that it can keep up with the full data rate on the ET ring. It can handle 
100kHz on my laptop.

![Main window of RasterMon](https://github.com/JeffersonLab/RasterMon/wiki/images/main_window.png "Main window of RasterMon")

## Page index

* [Detailed usage](https://github.com/JeffersonLab/RasterMon/wiki/Detailed-Usage)
* [Building and installing the code](https://github.com/JeffersonLab/RasterMon/wiki/Building-and-Installing)
* [Expert level configurations](https://github.com/JeffersonLab/RasterMon/wiki/Expert-Level-Configuration)

# The Quick Guide
For the impatient shift worker.

## Using RasterMon code at JLab

At JLab, on the CLON machines, you can find a pre-compiled version in /home/clasrun/Rastermon/bin and the
libraries in /home/clasrun/Rastermon/lib. There is a script `rastermon.sh` that is aliases to `rastermon`
for the clasrun account on the clon machines. This script will setup and run the code. So all you need
to do start RasterMon is:
```shell
rastermon
```

You can then start the code and connect to the ET ring on clondaq6 with:
```shell
rastermon --et --host clondaq6
```

Or you can analyze a set of files with:

```shell
rastermon /cache/clas12/rg-c/data/clas_999999/clas_999999.evio.*   # replace with proper file path.
```

This will run through the set of EVIO files you specify on the commandline. You
can also use the GUI to select files or switch the ET under the "file" menu.

See ```rastermon --help``` for details on the commandline options.

In all of the above commands you can replace `rastermon` with `/home/clasrun/RasterMon/rastermon.sh` if you are using
a different account than clasrun, or the alias is somehow not working.

## Running RasterMon

Once you have the GUI running, you will find a set of tabs at the top of the screen where you can select
the different sets of histograms. The "scope" tab shows the time evolution of the raster signals. If you "pause"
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
in question will be drawn correctly as soon as there is some data in it.