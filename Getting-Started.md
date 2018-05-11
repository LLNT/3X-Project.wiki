**3X Project** is an open source project for the game _**The Lost Books**_.<br>

## Python

**Notice** that we haven't a stable release of the project by now. To try on the latest progress of the project, you must have an environment compatible with Python 3. Versions larger than 3.4.0 are recommended.<br>
[**Python**](https://www.python.org/) is a powerful but easy to start programming language. To develop Python applications and run Python scripts, you must have a Python environment first. You can also check documentation and FAQs on www.python.org.<br>
[**Click here**](https://www.python.org/downloads/release/python-365/) to download the executable installer of Python 3.6.5. For Linux, `sudo apt-get install python3` to install the latest Python 3 release.

## About 3X Project

3X Project will make a strategic game (_**The Lost Books**_) which has tile-based maps, turn-based battles and role-playing style. Our team [**LLNT**]() defines it as a [TRPG](https://en.wikipedia.org/wiki/Tactical_role-playing_game), which has [Fire Emblem Series](https://www.nintendo.co.jp/fe/index.html),  [Ogre Battle Series](https://en.wikipedia.org/wiki/Ogre_Battle) and many other works as outstanding masterpieces. The story of our game has a similar style as Fire Emblem Series. It took place in a fantastic Medieval-like world. Chivalry and magic is major motives of the story.<br>
3X Project can be divided into five major parts. To write and construct story and dialogues, settings of the characters; To depict artworks and design art style; To compose, arrange music and design sound effect; To implement system, logic engine and user interface; To design battle maps, formulae and adjust numeric data. In brief, the five parts are: **Story**, **Art**, **Sound**, **Program** and **Game Design**. This page will concentrate on **Program** part. For **Story**, please check the ["Articles"]() section of the wiki. For **Art** and **Sound**, check the ["Galleries"]() section. For **Game Design**, check the ["Game Concepts"]() section.<br>
All resources needed are included in the 3X-Project root directory. `audio`, `data`, `img` and `save` are resource packages. They are required when running the application (_**The Lost Books**_). Only `src`is the code of the application. Other files and directories are not necessary to some extent. The application generally build up of three parts. In package `display_item`, a user interface is developed by [Pyglet](https://bitbucket.org/pyglet/pyglet/wiki/Home) and [cocos2d](https://pypi.org/project/cocos2d/). Most modules in `src` package function as a logic engine to handle operations of the player and controlling the flow of the game. The module `ai_controller.py` serves as an intelligent machine which makes decision for the computer player in the game.<br>
For further information of the construction and function of the application and it's packages and modules, check the [**Developer's Manual**]().

## Clone and Build

[The master repository](https://github.com/LLNT/3X-Project) of 3X Project belongs to **LLNT**.<br>
You can get a copy of the project by `git clone https://github.com/LLNT/3X-Project.git`.<br>
Or directly [download the zip archive](https://github.com/LLNT/3X-Project/archive/master.zip).<br>
Run your bash or terminal under 3X-Project directory, or chdir to 3X-Project directory. Then use Python 3 interpreter to run `src/main_display.py`, as:<br>
`python src/main_display.py` or `python3 src/main_display.py`.