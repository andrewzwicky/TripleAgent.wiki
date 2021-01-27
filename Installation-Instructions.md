The following steps will install the basic plotting functionality, allowing you to analyze the pre-parsed replays and plot the results.

1. Install [Python 3.8](https://www.python.org/downloads/): 
    - Here is a good [walkthrough](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html).  You don't need to install Python 3.7.4 specifically, just the latest 3.8 release.
    - Make sure when you install, that python is added to your `PATH`, this will allow you to run python scripts from anywhere on your machine. [Windows Specific Instructions](https://docs.python.org/3/using/windows.html#installation-steps)

2. Clone [Triple Agent Repository](https://github.com/andrewzwicky/TripleAgent)
    - "Cloning" a repository is a way to get a copy of that repository onto your computer.  Cloning also keeps a link to the original repository, so that updates can be easily downloaded in the future.
    - Downloading a .zip is also an option, but would need to be re-downloaded each time updates are made.
    - Cloning requires Github account, downloading .zip does not.
    - I've found [Github Desktop](https://desktop.github.com/) is the simplest way to clone Github repositories ([Github Desktop Cloning Instructions](https://help.github.com/en/desktop/contributing-to-projects/cloning-a-repository-from-github-to-github-desktop)).
    - If you're familiar with git, you can use any preferred method to clone the repository onto you computer.

3. Install Python Libraries
    - Triple Agent uses a few third party python packages to produce the pretty plots and crunch the numbers.
    - These are installed using `pip` (Python Package Installer), which is installed automatically when you install Python.
    - First, navigate to the cloned Triple Agent folder.
![main screen](https://raw.githubusercontent.com/andrewzwicky/TripleAgent/master/triple_agent/images/wiki/ta_repo.png)
    - Then type `powershell` in the address bar.
![main screen](https://raw.githubusercontent.com/andrewzwicky/TripleAgent/master/triple_agent/images/wiki/open_ps.png)
    - In PowerShell prompt, type `pip install .[plot]` and hit enter to install the dependencies.
![main screen](https://raw.githubusercontent.com/andrewzwicky/TripleAgent/master/triple_agent/images/wiki/ps.png)
    - NOTE: you may need to run powershell as admin to run this.  You can try installing with `--user` at the end to only install these dependencies for your user account.


NOTE: This installs all the functionality needed to inspect game data, plot different parts of the data, etc.  This does not install the necessary functionality to parse timelines.  This functionality is not portable enough for me to support installation on other people's machines _yet_.  It's coming, but may be a longs ways off due to the nature of OCR.  See [[Parsing Quirks]] for more information.