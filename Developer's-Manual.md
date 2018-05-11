This manual guides new developers and contributors to learn about the structure and system of the 3X Project, and also provides with a reference to all packages and modules involved. Before going on, make sure you have installed Python 3 and scanned the brief introduction to the project, and you can get that information [here](https://github.com/LLNT/3X-Project/wiki/Getting-Started).

## Important Notice
Important notice broadcast to all contributors are listed here. For detail notice to members of [LLNT]() only, please check a further [notice page](https://github.com/LLNT/3X-Project/wiki/Notice).

## Development Environment

We assert that you have prepared for developing a python-based project. Detail requirements and more tools are shown here. You can use `pip` tool to get python modules as `pip3 install pyglet` or `python3 -m pip install pyglet`. You can specify the version by `pip3 install pyglet==1.3.0`.

### Requirement

Following modules or plugins are necessary for build and development. Versions shown are the versions the current developer team is applying. However, different versions may also work.


* [Python 3.6.1](https://www.python.org)
* [Pyglet 1.3.2](https://bitbucket.org/pyglet/pyglet/wiki/Home)  &nbsp;&nbsp; **1.3.0 also works while 1.3.1 does not work**
* [cocos2d 0.6.5](https://pypi.org/project/cocos2d/)


### Tool Chain

Following tools are used by the current developer team. Versions shown are the versions the team is applying. However, different versions may also work. Minor tools like *Microsoft Paint* and customized minor tools like *csv2json* in the [tools](https://github.com/LLNT/3X-Project/tree/master/tools) directory are not mentioned. Most of the tools are not necessary for every developer.

* [pygame 1.9.3](https://www.pygame.org/news) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A python module for 2D game engine.
* [NumPy 1.11.3](http://www.numpy.org/) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A python module for mathematical processing.
* [PyQt5 5.10.1](https://pypi.org/project/PyQt5/) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A python module for Qt5 framework.
* [PyInstaller 3.3.1](http://www.pyinstaller.org/) &nbsp;&nbsp; A python module compressing and releasing python scripts to executables.
* [Tiled 1.1.1](https://www.mapeditor.org/) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A tiled map editor.

## Documentation

We prepared a great deal of documents as a guide and reference. The documents can split into two main parts. One part is for the logic engine, AI controller and the user interface. That bunch of documents describe the function and usage of the python packages and modules. The other part describe the format and meaning of the data. The data are stored in `data` package and are embedded in json format. Most [events]() and [maps]() are edited as data files. To get further knowledge about the data, you should check pages for [game concepts]() first.<br>

* [Modules Reference](https://github.com/LLNT/3X-Project/wiki/Module-Reference)
* [Data Description]()

## Bug List

[A particular page](https://github.com/LLNT/3X-Project/wiki/Bug) is used to record bugs detected and their detail information. It guides system developer to handle the bugs and to monitor the system health of the application.<br>
Bugs are classified into five ranks according to the importance. They are **FATAL** bug (rank 0), **CRITICAL** bug (rank 1), **HIGH** importance bug (rank 2), **MEDIUM** importance bug (rank 3), **LOW** importance bug (rank 4). Fatal bugs may result in the fail of the application.<br>
The bug list is verified and edited by LLNT. If other developer or contributor detects any bugs, the bugs should be reported as an [**issue** of the repository](https://github.com/LLNT/3X-Project/issues).

## Version History
We haven't presented a stable release yet. For history of developing project, please check the [commits](https://github.com/LLNT/3X-Project/commits/master) of the project repository.<br>
[This page is reserved for release versions](https://github.com/LLNT/3X-Project/wiki/Version-History).

## Development Calendar
Features of the active sprint are shown here. Click [here](https://github.com/LLNT/3X-Project/wiki/Development-Calendar) for the full development calendar.

### Sprint 18.5.9
* Fix UD21
* AutoEndTurn Switch
* Enemy&Ally Phase Banner
* Attack Range
* HP Gauge Style
* Highlight Style
* On Selection Style