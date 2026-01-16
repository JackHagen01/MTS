# P2: Multi-Thread Scheduling

## Overview

A simulation of an automated control system for a railway track using multiple threads, mutexes, and condition variables. Created for CSC360: Operating Systems.

## Features

- Simulates a automated control system for trains inputted by the user
- Each train is a thread, which are selected for crossing by the dispatcher thread
- Loading and crossing events are outputted to stdout and output.txt
- Output includes a timestamp for each event
- Four mutexes and one convar are used to protect important data structures and schedule the trains
- Trains are scheduled in a priority queue based on priority and direction

## Compilation and Execution

Compile with:
`gcc mts.c -o mts -lpthread`
or using provided Makefile:
`make`

Run with .txt file as input:
`./mts input.txt`

### Input File Format

Each line of the .txt file corresponds to a single train.

Lines are formatted with the direction, load time, and cross time, each seperated by a single space.

Direction is passed as a single character 'e', 'E', 'w', or 'W'.

Load time and cross time are passed as tenths of a second, e.g. 10 = 1.0s.

Capitalization of the direction character determines priority, high priority = capital.

e.g. `E 6 7` = High priority eastbound, with a load time of 0.6s and cross time of 0.7s.

## Use Example

Three input files are included, each with different trains and lengths.

Expected output for input.txt:

```
00:00:00.3 Train  2 is ready to go East
00:00:00.3 Train  2 is ON the main track going East
00:00:00.6 Train  1 is ready to go West
00:00:01.0 Train  0 is ready to go East
00:00:01.3 Train  2 is OFF the main track after going East
00:00:01.3 Train  1 is ON the main track going West
00:00:02.0 Train  1 is OFF the main track after going West
00:00:02.0 Train  0 is ON the main track going East
00:00:02.6 Train  0 is OFF the main track after going East
```

Expected output for input2.txt:

```
00:00:00.3 Train  1 is ready to go East
00:00:00.3 Train  1 is ON the main track going East
00:00:00.4 Train  3 is ready to go West
00:00:00.5 Train  5 is ready to go East
00:00:00.6 Train  2 is ready to go East
00:00:00.7 Train  1 is OFF the main track after going East
00:00:00.7 Train  3 is ON the main track going West
00:00:00.9 Train  4 is ready to go West
00:00:01.0 Train  0 is ready to go West
00:00:01.2 Train  3 is OFF the main track after going West
00:00:01.2 Train  4 is ON the main track going West
00:00:01.5 Train  4 is OFF the main track after going West
00:00:01.5 Train  2 is ON the main track going East
00:00:02.2 Train  2 is OFF the main track after going East
00:00:02.2 Train  0 is ON the main track going West
00:00:02.7 Train  0 is OFF the main track after going West
00:00:02.7 Train  5 is ON the main track going East
00:00:03.7 Train  5 is OFF the main track after going East
```

Expected output for input3.txt:

```
00:00:00.1 Train 12 is ready to go East
00:00:00.1 Train 12 is ON the main track going East
00:00:00.2 Train  5 is ready to go East
00:00:00.2 Train 10 is ready to go East
00:00:00.3 Train  1 is ready to go West
00:00:00.3 Train  9 is ready to go West
00:00:00.3 Train 11 is ready to go West
00:00:00.4 Train  0 is ready to go East
00:00:00.4 Train  4 is ready to go West
00:00:00.4 Train 12 is OFF the main track after going East
00:00:00.4 Train  1 is ON the main track going West
00:00:00.5 Train  6 is ready to go West
00:00:00.6 Train  3 is ready to go West
00:00:00.7 Train  7 is ready to go East
00:00:00.9 Train  8 is ready to go West
00:00:01.0 Train  2 is ready to go East
00:00:01.3 Train  1 is OFF the main track after going West
00:00:01.3 Train 11 is ON the main track going West
00:00:01.9 Train 11 is OFF the main track after going West
00:00:01.9 Train  0 is ON the main track going East
00:00:02.4 Train  0 is OFF the main track after going East
00:00:02.4 Train  4 is ON the main track going West
00:00:03.2 Train  4 is OFF the main track after going West
00:00:03.2 Train  6 is ON the main track going West
00:00:03.5 Train  6 is OFF the main track after going West
00:00:03.5 Train  7 is ON the main track going East
00:00:04.0 Train  7 is OFF the main track after going East
00:00:04.0 Train  9 is ON the main track going West
00:00:04.7 Train  9 is OFF the main track after going West
00:00:04.7 Train  3 is ON the main track going West
00:00:05.4 Train  3 is OFF the main track after going West
00:00:05.4 Train  5 is ON the main track going East
00:00:06.3 Train  5 is OFF the main track after going East
00:00:06.3 Train  8 is ON the main track going West
00:00:07.3 Train  8 is OFF the main track after going West
00:00:07.3 Train 10 is ON the main track going East
00:00:07.8 Train 10 is OFF the main track after going East
00:00:07.8 Train  2 is ON the main track going East
00:00:08.3 Train  2 is OFF the main track after going East
```

## Author

Jackson Hagen V01029307
