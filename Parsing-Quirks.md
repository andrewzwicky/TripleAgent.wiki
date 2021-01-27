At this time, parsing replays _may_ work on other people's computers, but I haven't tested it yet.  It is certain to only work on Windows computers.

### 1. Display Resolution
There are many hardcoded values for offsets, widths, lengths, etc. that are set for 1920x1080 resolution.

example: [parse_timeline.py](https://github.com/andrewzwicky/TripleAgent/blob/c28a5b69833ab86a6295c76ec607c089609abc50/triple_agent/timeline/parse_timeline.py#L21-L55)


### 2. Monitor Capture
I run SpyParty on monitor 1, so the capture area that mss uses to get the screenshot is hardcoded to look at my monitor 1.  This is closely related to item #1 in this list.

example: [parse_timeline.py](https://github.com/andrewzwicky/TripleAgent/blob/c28a5b69833ab86a6295c76ec607c089609abc50/triple_agent/timeline/parse_timeline.py#L147-L160)

### 3. Hardcoded Window Names
Due to a quirk about how windows are captured and refreshed, I have some code to quickly move focus back and forth between SpyParty and Python to ensure that an accurate screenshot can always be captured.  There are many moving parts involved in this interaction, so I found that this was the easiest way to get results.  The downside is that I have hardcoded window names to swap between (`Powershell` and `SpyParty v...`).  Because users may be running from an IDE like PyCharm or directly in a command prompt, this may be difficult to resolve.

example: [parse_game_timelines_parallel.py](https://github.com/andrewzwicky/TripleAgent/blob/2cd68f5f5e4e7bd3a3f9b795354183b2c698baf4/triple_agent/timeline/parse_game_timelines_parallel.py#L27-L45)
