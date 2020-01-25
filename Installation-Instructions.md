The following steps will install the basic plotting functionality, allowing you to analyze the pre-parsed replays and plot the results.

1. Install [Python 3.7](https://www.python.org/downloads/): 
    - Python 3.8+ will likely work, but I haven’t tested it.

2. Clone [Triple Agent Repository](https://github.com/andrewzwicky/TripleAgent)
    - Cloning this repository is the easiest way to get the data onto your computer & easily get updates in the future.
    - .zip is also an option, but would need to be re-downloaded each time.
    - Cloning requires Github account, downloading .zip does not.
    - I've found [Github Desktop](https://desktop.github.com/) is the simplest way to clone Github repositories.
    - Follow the [Instructions](https://help.github.com/en/desktop/contributing-to-projects/cloning-a-repository-from-github-to-github-desktop).

3. Install Python Libraries
    - Triple Agent uses a few third party python packages to produce the pretty plots and crunch the numbers.
    - These are installed using `pip` (Python Package Installer), which is installed automatically when you install Python.
    - First, navigate to the cloned Triple Agent folder.

    - Then type `powershell` in the address bar.
    - In PowerShell prompt, type `pip install .[plot]` to install the dependencies.


All of the examples are stored as [Jupyter Notebooks](https://jupyter.org/).  To run the examples locally after installing, run `juypter lab`.  You can then navigate to the particular example, modify it if desired, and re-run the notebook.  More details can be found on the Juypter Lab [documentation](https://jupyterlab.readthedocs.io/en/latest/user/notebook.html).

