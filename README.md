# free-rooms-bfcai

A page that shows which lecture halls and rooms at the Faculty of Computers and AI, Benha University, are free at a given time.

The page: https://sherifazb.github.io/free-rooms-bfcai/

## What it shows

- 16 rooms: lecture halls 1 to 5, and rooms 1, 3, 4, 5, 6, 7, 8, 9, 10, 11 and 12
- Saturday to Thursday, with 12 slots of 45 minutes starting at 9:00
- for each room, the free time ranges in the chosen day
- a day picker that shows how much of each day is free, with today marked
- filters for all rooms, lecture halls only, or rooms only
- the current slot highlighted while the page is open
- light and dark themes

The schedule is written into the page. For each room and day it stores which of the day's slots are busy, and the page turns the free ones into time ranges. There is no server and no request.

## The limit the page states

Free means no lecture or section is written in the schedule at that time. Labs and room 2 are not included.

## Files

- `index.html`: the whole page. Arabic, right to left, standalone, with no build step and no dependencies.
