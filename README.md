# The Fifth Solve

Gregor Habitzreither, Paul Suedes and Nils Boehm  
Data Literacy 2026, University of Tübingen  
<https://github.com/habicht12/the-fifth-solve>

## Research question

**Do speedcubers take longer or fail more often on their fifth solve when a personal record is still on the line?**

Imagine your best average for the 3×3×3 cube is 10.00 seconds. In the first four attempts of a competition round, you get 9.00, 9.80, 10.20 and 11.00 seconds. You have one solve left.

Under the [World Cube Association rules](https://www.worldcubeassociation.org/regulations/#9f8), the fastest and slowest of the five times are dropped. The other three count towards your average. Finish in 9.90 seconds and you set a new record of 9.97. Take just 0.20 seconds longer and you miss it.

It’s tempting to blame a slow finish on nerves. But a record often comes within reach because the first four solves went unusually well. Even if you feel perfectly calm, your next solve is likely to be closer to your usual pace. This is known as regression to the mean.

## Data

Our data come from the [World Cube Association results archive](https://www.worldcubeassociation.org/export/results). We’ll focus on official 3×3×3 rounds in the Average of 5 format from 2015 to 2025. Earlier results help us establish each competitor’s personal best going into the first round we study.

We’ll check our calculations against the published averages, distinguish failed attempts from attempts that never started and document which rounds we exclude and why.

## How we’ll compare rounds

For each round, we’ll use the first four times and the competitor’s personal best at that point to see whether the fifth solve could still decide the record. In those rounds, how often is the last solve slower than the average of the first four? A simulation in which pressure has no effect will show how much of a slowdown we might see just by selecting rounds this way.

Our main comparison is between two rounds from the same competitor. In one, the record is still on the line. In the other, it’s already out of reach. We’ll try to match these rounds as closely as possible in terms of recent form and the first four times.

For each pair, we’ll compare the fifth times if both solves were completed. Separately, we’ll look at how often the fifth attempt ends in a DNF (Did Not Finish). We’ll plot both differences with bootstrap confidence intervals and check how the results change when we match rounds more strictly.

## What else could we explore?

Do competitors slow down more when a record looks almost certain or when they have about a 50% chance of beating it? We could use past results or Monte Carlo simulations to estimate each competitor’s chances before the last solve.

We could also look at whether the pattern varies with experience or skill. Mixed models would let us account for the fact that many competitors appear in several rounds. Another option is to repeat the analysis with results that competitors submit themselves in the [SpeedSolving.com weekly competitions](https://www.speedsolving.com/competitions/results/export.html).

## Scope and limitations

The results can tell us when a record was within reach. They can’t tell us whether the competitor knew the time they needed, felt nervous or changed their strategy. The difficulty of the scramble and how well someone was doing that day could also affect the final solve.
