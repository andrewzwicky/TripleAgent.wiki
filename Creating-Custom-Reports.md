There are many existing reports available (all are shown off in the [examples](../tree/master/examples) folder).  This page will run through the steps of creating a custom report.

The full code for this example is found at [custom_query_example.ipynb](https://github.com/andrewzwicky/TripleAgent/blob/master/examples/custom_query_example.ipynb).

## Example 1. Flirt Attempts in First 15 Seconds
For this example, let's create a pie graph for games where the first flirt is _attempted_ (this is an important distinction) within the first 15 seconds of the game.  For most queries, there is a function called [`query`](../tree/master/triple_agent/reports/generic_query.py) which takes a whole lot of arguments, but we'll only be focusing on a few.

```python
def query(games, title, query_function)
```

`games`: This is a list of all the games to be included in this report.

`title`: This is the title string for the resulting graph

`query_function`: This is where the bulk of the work is done.  This function takes in the list of games and an input `Counter` class (extension of dictionary), and populates it with data about those games.  In this case, the counter will have only two keys: `True` and `False`.

```python
def _flirt_in_15_seconds(games, data_dictionary):
    for game in games:
        for timeline_event in game.timeline:
            if (
                timeline_event.category & TimelineCategory.ActionTest
                and timeline_event.mission & Missions.Seduce
            ):
                data_dictionary[True] += 1
                break
                
            if timeline_event.elapsed_time > 15:
                data_dictionary[False] += 1
                break
```

This function iterates over all games, and will either increment the counter for `True` if a flirt attempt is seen, or the timeline will move past 15 seconds, so we can increment the `False` condition and move to the next game.

```python
query(
    scl5_replays,
    'Flirt Attempt % Within First 15 Seconds',
    _flirt_in_15_seconds,
)
```

Will result in this nice pie chart:

![](https://github.com/andrewzwicky/TripleAgent/blob/master/examples/example_pictures/example_flirt_15.png)

There is some internal logic that tries to guess the output format (pie, line, stacked bar, etc.), but it can be forced to specific ones if desired (results not guaranteed).

## Example 2. First Completed Mission
This example will be very similar, but we'll be using more classifiers in the counter of our `query_function`, which will add more slices to our pie chart.

```python
def _first_mission_completed(games, data_dictionary):
    for game in games:
        first_mission = None
        for timeline_event in game.timeline:
            if timeline_event.category & TimelineCategory.MissionComplete:
                first_mission = timeline_event.mission
                break

        data_dictionary[first_mission] += 1
```

In this function, we want to make sure a few things are done.  We need to account for the case where no mission was completed during the game, so we first set `first_mission` to None, and then overwrite it later if a mission was completed.

Also, this will be different because we are using the missions themselves as the keys in our counter.  This means they will also be the legends for any resulting plots.

```python
query(
    scl5_replays,
    'First Mission Completed',
    _first_mission_completed,
)
```

Running this will result in another nice pie chart:

![](https://github.com/andrewzwicky/TripleAgent/blob/master/examples/example_pictures/example_first_mission.png)

However, this data may look nicer in a line plot.  We can do that by using `force_line=True`.

```python
query(
    scl5_replays,
    'First Mission Completed',
    _first_mission_completed,
    force_line=True,
)
```

Which results in this new plot, based on the same data:

![](https://github.com/andrewzwicky/TripleAgent/blob/master/examples/example_pictures/example_first_mission_line.png)

These custom queries can be combined with [[Running Reports on Filtered Game List]] to run targeted queries against certain venues, events, etc.  Good Luck!
