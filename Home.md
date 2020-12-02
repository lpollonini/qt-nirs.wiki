# What is QT-NIRS?

**Q**uality **T**esting NIRS is a MATLAB-based tool for the quality control of fNIRS measurements after data acquisition. Based on the photoplethysmographic waveform of the raw fNIRS scans, QT-NIRS is able to identify high- and low-quality fNIRS data at a subject, channel, or time-window level. The data quality is quantified using two metrics: the *scalp coupling index* (SCI) and *peak spectrum power* (PSP). After the quality control process, QT-NIRS can identify poor-quality data segments that can be corrected by external algorithms. Otherwise, QT-NIRS can select a subset of subjects (or channels) to be discarded from the analysis. Consequently, the number of spurious functional activations tends to decrease.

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

The Graphical User Interface (GUI) of QT-NIRS is made of three components: 

* Loader window

![Loader ](img/qtnirs_gui.png "QT-NIRS GUI")

* Visualizer window

![Visualizer](img/qtnirs_mainWindow.png)

* Channel selection window 

![Visualizer](img/qtnirs_gui_channelSelection.png)

# Advanced mode



# Integration with Homer and Brain AnalayzIR



# Citation




