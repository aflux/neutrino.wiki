### What Neutrino can do

Everything is image.<br>
The space of parameters of a function, the raw data from experimental acquisition, the results from a complex operation involving multiple channels in an experiment. In many cases results or hypothesis can be represented by means of 2-dimensional datasets. A 2-dimensional dataset can be regarded as an _image_.

The problem neutrino addresses (is aiming to address) is the lack of software able to manipulate matrices of different, and user-defineable, datatypes (like Matlab, Octave, ...) **and** give a fast, interactive representation of them, like Image/J. 

The speed and the interactivity are ensured by fully C++ code, where Qt/Qwt are used only for GUI creation and interaction with the user while calculations are performed in separate classes (available for independent linking).

The generic classes are exposed so to ease the production of plugins, loadable in the framework of Qt plugin and able to fully interact with the application.

The need of fast prototyping -- i.e. the ability of writing your on code snippet being applied on the loaded matrix -- is addressed to by loading Neutrino as a python module instead of a standalone application.
This exposes every data structure and already implemented method to the python thread, enabling the user to create macros or access data for his/her own analysis functions.

In summary:
* load multiple images from standard or less standard file formats
* explore the image (magnification, colormaps, rectilinear and curvilinear lineouts)
* perform complex calculations involving one or more image; already included tools are 2d-wavelet for interferogram analysis and VISAR analysis (both relevant for plasma physics); calculation capabilities can be expanded by C++ plugins or Python scripts
* export results to standard or proprietary formats, including vectorial (svg, pdf) for fast data presentation

### What Neutrino can't do (yet)

* Direct data acquisition from devices (is expected to come from Python::ctypes, to overcome limitations of proprietary drivers; from the internals point of view, Neutrino is datastream-ready)
* Easier operations between matrices (practical use still missing)


### What Neutrino won't (ever) do

* _dumno_