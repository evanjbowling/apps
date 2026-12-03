I want a single page application that can generate an organized yearly
calendar. The calendar should fit within a single page and is meant to support a printable format.

Inputs: there is really only one input: year. We can make this a nice textbox that also has left/right arrows next to it to make it easy to select the next
year.

View Requirements:

- all 12 months of the year shall be displayed
- the months should be displayed roughly in a 6 row x 2 column matrix
- it's not exactly a matrix, because the months should blend together to
  make the grid dense. This means that if January ends on a Wednesday
  then February should start on the same row on Thursday. Each column
  of the matrix should have exactly 7 day columns within it.
- the 7 days should be labeled with concise labels: Mo, Tu, We, Th, Fr, Sa, Su
- the calendar should display Mondays first (this puts the weekends on one side)
- the calendar should also compute week numbers using a one-based index (from 1 to roughly 52 or 53)
- the week number should start on whatever week Jan 1 falls on whether that's Monday or Sunday. In this calendar if even a single day falls on the week, then
that's week 1.
- the actual calendar days should be a grid and have the day number within it
- there should be a thicker border around all the days of a particular month
  to help give a visual cue of when the month starts/ends

Asthetic:

- the whole calendar should look like one clean grid that you can read top-down from the left column
to the right column.

Example:

Here's the top left of what Jan would look like:

2026 Yearly Calendar

| Week | Month | Mo | Tu | We | Th | Fr | Sa | Su | | Week | ...
|----- | ----- | -- | -- | -- | -- | -- | -- | -- | | ---- | ...
|    1 |   Jan | 29 | 30 | 31 |  1 |  2 |  3 |  4 | 

Technology:

- use whatever front-end tools you want
- this can have an npm build system if you want and use JS or TS
- it can use react or vue
- ideally you should use as few dependencies as possible and have a modest amount of components
  or functions.

Testing:

- you can use the browser to render and view the output to confirm it

For now, you will need to build and execute within a docker container.

Let me know when it's done. 
