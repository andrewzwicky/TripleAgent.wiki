The following steps will install the basic plotting functionality, allowing you to analyze the pre-parsed replays and plot the results.

1. Install  [Python 3.7.X](https://www.python.org/downloads/)
1. Clone this repository
2. Navigate to the cloned folder and open a command prompt
3. Run `pip install -e .[plot]`

All of the examples are stored as [Jupyter Notebooks](https://jupyter.org/).  To run the examples locally after installing, run `juypter lab`.  You can then navigate to the particular example, modify it if desired, and re-run the notebook.  More details can be found on the Juypter Lab [documentation](https://jupyterlab.readthedocs.io/en/latest/user/notebook.html).

__Advanced__: If you want to install the parsing or fetching functionality, you can also add `,fetch` or `,parse` to the `pip` command.  e.g. `pip install -e .[plot,parse,fetch]`.  __At this time, the parsing functionality is unlikely to work for others__.  See [[Parsing Quirks]] for more information.

