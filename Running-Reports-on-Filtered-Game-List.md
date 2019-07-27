There are many existing reports available (all are shown off in the [examples](../tree/master/examples) folder).  However, as a general rule, the reports in the examples folders are run against all the games in SCL5.  It's possible to provide a more narrow filter as well.

`get_parsed_replays` is the method that returns `Game` objects.  All parsed games that have added to the repository are available to this search.  See [[Available Parsed Replays]] for more information.

The argument to `get_parsed_replays` is a function.  This function takes one argument, an instance of [`Game`](../tree/master/triple_agent/utilities/game.py), and returns `True` or `False`.  Each game instance that the filter function returns `True` is included in the final list, and instances that return `False` are excluded.

The full code for this example is found at [custom_filter_example.ipynb](https://github.com/andrewzwicky/TripleAgent/blob/master/examples/custom_filter_example.ipynb).

For example, the included `select_scl5` function looks like this:

```python
def select_scl5(game):
    return (
        game.event == "SCL5"
        and game.spy not in SCL5_DROPPED_PLAYERS
        and game.sniper not in SCL5_DROPPED_PLAYERS
    )
```

If I wanted to instead return only games on Veranda that lasted fewer than 1 minute, I could use this filter function instead.

```python
from triple_agent.replays.get_parsed_replays import get_parsed_replays

def select_short_veranda(game):
    return game.venue == "Veranda" and game.duration < 60

short_veranda_games = get_parsed_replays(select_short_veranda)
```

`short_veranda_games` can now be used in any of the pre-defined reports to analyze game data!
