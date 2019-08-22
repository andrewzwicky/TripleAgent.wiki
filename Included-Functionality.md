There are several important functions that TripleAgent is able to perform.  **If you are only interested in analyzing the already available game data, please skip to Analyze**.

## Fetch
TripleAgent can fetch replays from the [SpyParty Fans](https://www.spypartyfans.com/) website, given an event name which matches the SPF websites's event name.

This is covered in [fetch_scl5_replays.py](../blob/master/triple_agent/replays/fetch_scl5_replays.py).  This file is really more generic than the name implies, so it should likely be changed in the future.

## Parse
The main innovation in TripleAgent is the ability to take a SpyParty replay file and parse the timeline images into text.  In summary, this is done by using [pyautogui](https://pyautogui.readthedocs.io/en/latest/) to scroll the timeline, [mss](https://pypi.org/project/mss/) to grab screenshots of the timeline, and [tesseract](https://github.com/tesseract-ocr/tesseract) and [pytesseract](https://pypi.org/project/pytesseract/) to turn the images into actual text.

## Analyze
The TripleAgent repository contains already parsed games that can be analyzed / queried _without any 3rd party libraries_.  The games are stored as `Game` objects (found in [game.py](../blob/master/triple_agent/utilities/game.py)).  Anything available can be obtained using python scripts, but I won't make any guarantees that it will actually be useful 😁.

## Plot
TripleAgent data is often better viewed in charts & graphs, and the included examples use [matplotlib](https://matplotlib.org/), [pandas](https://pandas.pydata.org/) and [Jupyter Notebook](https://jupyter.org/) to visualize the underlying data.
