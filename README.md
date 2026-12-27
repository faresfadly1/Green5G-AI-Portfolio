# Green5G AI

![Green5G AI: when can a 5G station sleep, and where should the next phone connect? With a screenshot of the scheduler page.](assets/cover.png)

Our team project at OSTİM Technical University started with one question: **when can a 5G base station go to sleep without cutting someone off?** Then our professor added a second one: **if one station is almost full, can the next phone join the other one?**

We built a complete 5G network in software, measured it, and tried simple rules against AI on both questions. In our latest results the simple rules did as well or better.

*Everything here was tested in simulation. The phones and the radio are simulated, and power, load and capacity are estimates. No real base station was used.*

## What is real and what is simulated

| Part | Status |
| --- | --- |
| 5G core software (Open5GS), signalling and data traffic | Real software, running in containers |
| Base stations, phones and radio | **Simulated** with UERANSIM, without radio waves |
| Traffic, load, packet loss and time to join | Measured in the lab, with traffic that we generated |
| Power, energy savings and cell capacity | **Estimated** with a model, not measured with a meter |
| Forecasts, optimizer, controller and dashboard | Real code, tested only in this lab |
| Behaviour in a live mobile network | **Not tested** |

A saving of about 30% here means 30% of the *estimated* energy of two *simulated* stations. It says nothing yet about the bill of a real operator.

## What it does

- **Runs a 5G lab:** an Open5GS core, two simulated base stations and ten simulated phones
- **Watches it:** live values, history and alerts in our own dashboard and in Grafana
- **Saves energy:** puts the second station to sleep when nobody needs it and wakes it up again
- **Places new phones:** compares both stations before a phone joins, and explains the choice
- **Stays careful:** checks every phone after a change and undoes the change if one loses service

![The dashboard shows two simulated phones on the first base station while the second station sleeps.](assets/overview.png)

*A quiet moment in the lab: both phones are on the first station and the second one sleeps. The 38.6% on screen is an estimate for that moment. The averages of the full runs are [below](#can-a-station-sleep).*

## How it fits together

![Architecture: the simulated 5G network sends measurements to Prometheus. Forecasts use them. The smart scheduler places a new phone, and the energy controller puts station B to sleep or wakes it.](assets/architecture.svg)

## Can a station sleep?

A quiet station can still have a phone connected to it. In our controller, even one connected phone keeps that station awake.

![Station B stays on while a phone is connected. Once B is empty, the controller checks the load on A.](assets/cell-sleep.svg)

Once the station is empty, there's a second check: can the other one handle more traffic? We tried two ways of answering that. One uses the current load. The other uses a five-minute traffic forecast and a CP-SAT optimizer.

We ran the same traffic three ways on each of three simulated days:

| Controller | Estimated energy per run | Estimated saving | Interruptions of 1 s or longer |
| --- | ---: | ---: | ---: |
| Both stations always on | 187.8 ± 0.9 Wh | Baseline | 0 |
| Current load and fixed rules | 125.7 ± 3.8 Wh | **33.1 ± 1.8%** | 0 |
| Forecast and optimizer | 133.2 ± 2.8 Wh | **29.1 ± 1.2%** | 0 |

These are means ± standard deviations for three runs per setting.

**Why did the rules save more?** The decision log had the answer for the second round. The forecast woke the second station about six minutes earlier, with only two phones registered. More phones then joined it, and each one kept it awake until it disconnected.

The rules came out ahead in all three rounds, but the sample is small (paired t-test, p ≈ 0.08), and an earlier version gave the opposite result.

![The results page compares the versions of the energy experiment. The final set of nine runs is labelled Version 4.](assets/results.png)

*Each dot is one run. The white marks show the averages. Version 4 is the comparison in the table.*

## Where should the next phone connect?

The simulated phones don't look at load when they pick a station. The Smart Scheduler does. It compares load, free capacity, a one-minute forecast and estimated energy, and starts the new phone on the better station. Phones that are already connected are never moved.

![The Smart Scheduler page. The first station is at 92% load with eight phones, the second at 9% with one phone. The second one is recommended.](assets/scheduler.png)

*Live in the lab: eight phones on the first station (gNB-1), one on the second (gNB-2). The yellow note is our anomaly detector. It isn't used to the steady test traffic.*

Afterwards it asks the phone where it really is, and keeps the reasons:

![The logged decision: the second station was recommended, and the phone really joined it. No other phone lost its service.](assets/scheduler-decision.png)

We compared it with a simple rule that only looks at the current load, and with no scheduler at all:

![Runs in which the new phone joined the station with less demand: 8 of 14 without a scheduler, 14 of 14 with the simple load rule, 13 of 14 with the smart version.](assets/scheduler-runs.svg)

- **Looking at load helped.** Without a scheduler, the phone's choice was close to luck.
- **The AI version did not beat the simple rule.** They made the same choice in 13 of these 14 cases. In the other one, the load reading was wrong and the AI version picked the busier station.
- **Users would notice only when a station is nearly full.** There, the average packet loss was 0.69% without a scheduler (2.56% in the worst run) and 0.00% with either method.
- **Neither method saw a sudden jump coming.** When traffic jumped 12 seconds before the phone joined, no scheduler did better, by luck.

That's two to four runs per situation, 74 short runs in total, 70 of them valid. It shows a tendency, not a proof.

This is not a MAC scheduler: it chooses a station and doesn't divide up the radio. In our lab the phone is steered from outside. A real network would need another way, such as redirection.

## Who did what

We're a team of four, and each of us leads one area. This is how my work fits in.

**What I lead**

- **Network monitoring:** Prometheus, Grafana, alerts and the live network map
- **Dashboard:** the React pages and the FastAPI backend
- **System integration:** making the network, the monitoring, the forecasts and the controller work as one system
- **Smart Scheduler:** the station choice for new phones, its test runs and the comparison

**What I contributed to the first prototype**

I put together the first version in which everything worked together. It included early versions of parts that teammates lead, such as the controller, the power estimate, the AI and the 5G network. For the controller, I worked on the sleep rules and safety checks from our team plan. It isn't my work alone.

**How the final work is divided**

I lead monitoring, the dashboard, the integration and the scheduler. My teammates lead the controller, the AI, and the 5G network with its traffic. The report, the slides and the demo belong to all of us.

**How AI tools were used**

I built the prototype, the dashboard and the scheduler with Claude Code, an AI coding assistant. It wrote most of the code and tests, and the first drafts of the documents, including this page. I set the goals and limits, decided which experiments to run and which results count as final, and approved what we published.

## Built with

| Part | Tools |
| --- | --- |
| 5G lab | Open5GS, UERANSIM, Docker |
| Monitoring | Prometheus, Grafana |
| Forecasts and decisions | Python, scikit-learn, Google OR-Tools (CP-SAT) |
| Dashboard | React, TypeScript, FastAPI |

## Where it stands

The energy part is finished. The Smart Scheduler works in the lab and is being reviewed by the team. Next I'd make the load readings faster and more accurate, because a wrong reading caused its one bad choice.

The team keeps the source code in a private repository. This page shows the results.
