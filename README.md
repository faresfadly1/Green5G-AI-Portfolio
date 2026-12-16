# Green5G AI

**When can a 5G base station go to sleep without cutting someone off?**

That was the question behind our team project at OSTİM Technical University. I set up a 5G lab with Open5GS and UERANSIM, wrote the controller and built a dashboard so we could see why each station was awake or asleep.

![The lab dashboard shows two simulated phones connected to the first base station while the second station sleeps.](assets/overview.png)

*Both phones are on the first station here. The 38.7% on screen is an estimate at that moment. The averages across the full runs are [below](#what-we-found).*

## Why I check the phones first

A quiet cell can still have a phone connected to it. Looking at a traffic graph alone, it's easy to miss that. In my controller, even one connected phone keeps that cell awake.

![Station B stays on while a phone is connected. Once B is empty, the controller checks the load on A.](assets/cell-sleep.svg)

Once the cell is empty, there's a second question. If traffic picks up, will the other station be able to handle it? I tried two ways of answering that. One uses the current load. The other uses a five-minute traffic forecast and a CP-SAT optimizer.

## What we found

For each of three simulated days, I ran the same traffic pattern three ways. I also checked which station each phone joined at the start. One phone on the wrong station could change the whole experiment.

| Controller | Estimated energy per run | Estimated saving | Interruptions of 1 s or longer |
| --- | ---: | ---: | ---: |
| Both stations always on | 187.8 ± 0.9 Wh | Baseline | 0 |
| Current load and fixed rules | 125.7 ± 3.8 Wh | **33.1 ± 1.8%** | 0 |
| Forecast and optimizer | 133.2 ± 2.8 Wh | **29.1 ± 1.2%** | 0 |

These are means ± standard deviations for three runs per setting. We simulated the phones and radio links and used a power model to estimate energy. We didn't measure power at a physical base station.

**Why did the rules save more in these runs?** I went back to the decision log. In the second round, the forecast woke the second station about six minutes earlier, with only two phones registered. More phones then joined it. Each one kept it awake until it disconnected.

The rules came out ahead in all three rounds, but the sample is small (paired t-test, p ≈ 0.08). An earlier version gave the opposite result. I'd want to test more traffic patterns before picking a controller for a real network.

![The results page compares the different versions of the experiment. The final set of nine runs is labelled Version 4.](assets/results.png)

*Each dot is one run. The white marks show the averages. Version 4 is the comparison in the table.*

I built the dashboard with React and TypeScript, backed by FastAPI and Prometheus. The screenshots show our lab. The team keeps the source code in a private repository.
