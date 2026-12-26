# Animal Listener: experiment log

Can a small home setup learn the habits of two orange cats, and tell them apart?

Animal Listener runs on an old laptop with a missing screen. A USB camera checks the cat beds every five minutes during
the day, sounds can be recorded and measured, and an AI agent (Claude) keeps the notes. It looks for patterns. It does not
translate cats.

This repository holds the logs and results. Photos, recordings and the app itself are kept private.

## The cats

- **Louie:** slender and lighter, with faint stripes
- **Reggie:** darker and fluffy, with bold stripes

## What has been found so far

| Finding | Evidence | Limits |
|---|---|---|
| A bed does not identify a cat | Photos show each cat in the other one's bed | A handful of photos |
| Reggie's purr runs at about 26 pulses per second and swells about every 1.4 seconds | One 16-second recording | One cat, one night |
| The sound detector is built for meows and breaks purrs up | It cut that recording into 8 pieces | Not fixed yet |

The first finding overturned an early assumption. The first notes named the cats by which bed was in use, and those names
could not be trusted.

## The sorting experiment

The object detector (D-FINE, a ready-made model) can find a cat but cannot say which one. So the agent sorts one photo at
a time by looks:

1. It saves a first guess, which is never changed.
2. Each night it takes a second look at up to three photos.
3. When a photo shows something useful, it adds a lesson to the guide it reads before every guess.

- [LOG.md](LOG.md): each photo and who was in it
- [BENCHMARK.md](BENCHMARK.md): whether the guesses are improving
- [GUIDE.md](GUIDE.md): how to tell the cats apart, with lessons learned

The agent checks its own work, so the benchmark shows consistency, not accuracy. Only corrections from someone who knows
the cats can show how often it is right.

## Asking for new senses

The project uses [Sensorium](https://github.com/CollinPadd/sensorium), in which an agent asks for hardware by naming a
question it cannot answer without it. Three requests have been approved: see [REQUESTS.md](REQUESTS.md).

## Next

- Record in three spots over six days, to find where the cats call most
- Test a motion sensor on the cat tower
- Build a purr detector

Built with [Claude Code](https://claude.com/claude-code).