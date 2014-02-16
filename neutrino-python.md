Neutrino can be loaded as a Python module in an existing python session. The construction of the main module builds a new neutrino instance that can be controlled via python.

This opens the possibility to have python scripts interacting with the neutrino session. Two main goals are:

* use python as a macro-language for neutrino, to automatize actions

* use neutrino to extend functionalities in python, for example for image visualization and with neutrino calculation procedures

### Initialization

Neutrino must be constructed on a qApplication:

```python
from PyQt4 import QtCore, QtGui, uic
import PyNeutrino as pn
import sys

import signal
signal.signal(signal.SIGINT, signal.SIG_DFL)
a = QtGui.QApplication(sys.argv)
n = pn.neutrino()
```

### Methods

In order to interact with the neutrino session:

1. slots can be directly called as methods of the instantiated object. See [neutrino.h](https://github.com/aflux/neutrino/blob/master/src/neutrino.h). For example:

```
n.fileOpen("myfile")
```

