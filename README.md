# newyearbk

**Live:** https://eggmcflurry.github.io/newyearbk/

8-bit New Year's Eve live background: a party room with fireworks over the
city, a wall clock showing the real time, and a live countdown to midnight.
Two DJs (Marcus and Noah) play behind a booth with lasers while a crowd
dances in front of them, each dancer with their own moves.

At 00:00 it switches to "2027": the walls change colour every second, the
lasers multiply, confetti falls, everyone raises a glass of champagne and
the dog wakes up. The celebration lasts 90 seconds.

Recurring guests:

- **Arvid** walks in every 5 minutes in his bathrobe with a beer
- **The HUSS guy** in the front row shadow-boxes every 3 minutes
- **A food delivery rider** brings a bag once an hour

Style inspired by [live-backgroud](https://github.com/EggMcflurry/live-backgroud).

## Run locally

```sh
python3 -m http.server 8765
# open http://127.0.0.1:8765/
```

## Demo

Keys (click the page first):

| Key | What happens            |
| --- | ----------------------- |
| M   | midnight in 5 seconds   |
| A   | Arvid                   |
| H   | the HUSS guy            |
| F   | the food delivery       |

Or in the URL: `?preview=10` (midnight in 10 seconds), `?arvid=1`,
`?huss=1`, `?food=1`.
