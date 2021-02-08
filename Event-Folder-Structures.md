Triple Agent uses the folder structure of the replays to determine some metadata about the replays.  Each parsed replay has information about the `event`, `division`, and `week`.  These terms are pretty broad, and `division` may include both SCL divisions and Winter Cup groups, for example.  Here are some examples of how folder structures for existing events might be organized.

For SCL, there are both divisions, and the games are played in a particular order, so I store the replays in folder like this:
```
SCL6
   Diamond
      1
         ...replay
         ...replay
         ...replay
      2
         ...replay
         ...replay
         ...replay
   Platinum
      1
         ...replay
         ...replay
         ...replay
      2
         ...replay
         ...replay
         ...replay
   ...
```

For some Cups, there are groups (`division`), but the players are free to play games whenever they want.  In this case, division is used, but there are no sub-folders for `week`.  These folder structures can mixed as well.  In this example, the Bracket folder has weeks under it, indicating that there are weeks in the bracket.
```
Winter Cup 2020
   Blitzen
      ...replay
      ...replay
   Donner
      ...replay
      ...replay
   Bracket
      1
         ...replay
         ...replay
         ...replay
      2
         ...replay
         ...replay
         ...replay
```

If there are no set `divisions`, and the games are not ordered, the replay files can be simply put in the top level directory.
```
Venue Tournament
   ...replay
   ...replay
   ...replay
```

