### **UPDATE**: In order to read SNIRF files, QTNIRS uses the SNIRF class and methods from Homer3. This is a provisional measure to work with SNIRF while we work with an independent solution.


***

# What is QT-NIRS?

**Q**uality **T**esting **NIRS** is a MATLAB-based tool for the quality control of fNIRS measurements after data acquisition. Based on the photoplethysmographic waveform of the raw fNIRS scans, QT-NIRS is able to identify high- and low-quality fNIRS data at a subject, channel, or time-window level. The data quality is quantified using two metrics: the *scalp coupling index* (SCI) and *peak spectral power* (PSP). After the quality control process, QT-NIRS can identify poor-quality data segments that can be corrected by external algorithms. Otherwise, QT-NIRS can select a subset of subjects (or channels) to be discarded from the analysis with the ultimate goal of reducing the number of spurious functional activations.

## Advantages 

Vendor tools aimed to the quality assurance rely on the calibration process to enhance the *signal-to-noise ratio* (SNR). This process optimizes the fNIRS optodes gain at the beginning of the data collection. However, the optodes-scalp coupling is likely to change as the subject goes through the experimental tasks.

* Graphical feedback for the quality assessment of fNIRS scans.
* Compatible with .nirs and .snirf file formats.
* Hardware-independent implementation.
* GUI- and script-based operation.
* Individual and group quality report.
* Interface with Homer and Brain AnalyzIR toolboxes.

# Installation

The recommended way to install QT-NIRS is by cloning the repository. This will allow you to have a copy of the repository and also *pull* the most recent changes to your local installation.

1. Start Git Bash.

2. Change the working folder to the desired directory.
   1. `cd c:/my_repos/` 

3. Clone the repository using the URL 
   1. `git clone https://github.com/lpollonini/qt-nirs.git qtnirs_local` 

4. Now you have a local copy of QT-NIRS in the `c:/my_repos/qtnirs_local`.

5. Once the repository is cloned, start MATLAB, change the working directory to you local copy of QT-NIRS, and from the command window run `>> qtnir` to start the GUI.

Requirements:

* MATLAB 2019 or higher

# Example of use

The Graphical User Interface (GUI) of QT-NIRS is made of three components: the loader window, the visualizer window, and the channel selection window (from left to right in the figure).

![QT-NIRS windows](img/qtnirs_threeWindows.png)

The loader windows allows the user to import a scan (.nirs or .snirf), adjust the filtering  and processing parameters for computing the quality metrics, and run the quality assessment over the selected scan. After computing the quality metrics is done, the results can be graphical represented by using the visualizer window. 

The visualizer windows displays four panels to show the SCI, PSP and SQ results, and the inspector panel. Results from SCI and PSP (displayed in the first two panels, from the top) are represented as binary images/matrices. Within each image/matrix, a pixel represents a time window (with a user-specified duration) and its color encodes whether that pixel is considered *good* (white) or *bad* (black), according the metric displayed. The inspector panel is a dynamic tool for exploring the filtered signals of a particular channel for the whole recording or for a specific window. Users can activate the inspector mode by clicking on the *Inspect* button and a crosshair cursor will be enabled to select a channel to explore. The exploration of filtered signals can be done at window or channel level by using the left or right click of the mouse.

The channel selection window display a bar chart where channels are represented by bars, and their quality is encoded by the width of its bar. The user can set a desired quality level for the scan through the vertical slider tool (next to bar chart). By changing this quality threshold, the user can be informed about what channels are above (green) or below (grey) the threshold (dashed red line). The quality threshold is saved only after the *Save* button is pressed.

![Loading a file](img/LoadScan.gif)

For SCI, PSP, and SQ panels the Y-axis represents all the panels, the X-axis represents time

# Advanced mode



# QT-NIRS as a Brain AnalyzIR job

Prerequisites:

a) Copy the QT.m file to BrainAnalyzIR\+nirs\+modules\ folder

b) Copy the @QTNirs folder to BrainAnalyzIR\+nirs\+core\ folder

```
%QUALITY assessment via QTNIRS job
j = nirs.modules.QT();
j.qThreshold =0.70;
j.fCut = [0.5 2.0];
ScansQuality = j.run(raw);
ScansQuality.drawGroup('sqmask');
ScansQuality.drawGroup('bar');

%BASIC processing pipeline
job=nirs.modules.OpticalDensity;
job = nirs.modules.BeerLambertLaw(job);
Hb = job.run(raw);

%CHANNEL PRUNING based on QTNIRS results
Hb_pruned = Hb;
for i=1:length(raw)
   Hb(i) = Hb(i).sorted({'source', 'detector', 'type'});
   idxBadCh = find(ScansQuality(i).qMats.MeasListAct==0);
   fprintf('Scan:%i #BadChannels:%i\n',i,length(idxBadCh)/2);
   Hb_pruned(i).data(:,idxBadCh) = nan;
end
```




# Citation




