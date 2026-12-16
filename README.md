# Green5G AI

**When can a 5G base station go to sleep without cutting someone off?**

That was the question behind our team project at OSTİM Technical University. I built a small 5G lab with Open5GS and UERANSIM, wrote the controller and made a dashboard so we could see what the network was doing when the controller made a decision.

![Two examples from the lab. Station B must stay on if a phone is connected. When B is empty, the controller checks whether A can handle the load.](assets/cell-sleep.svg)

## Why I check the phones first

A quiet cell can still have a phone connected to it. Looking at a traffic graph alone, it's easy to miss that. In my controller, even one connected phone keeps that cell awake.

Once the cell is empty, there's a second question. If traffic picks up, will the other station be able to handle it? I tried two ways of answering that. One uses the current load. The other uses a traffic forecast and an optimizer to plan ahead.

## How I compared them

I replayed the same traffic pattern with both controllers and with both stations left on. I also checked which station each phone had joined at the start. One phone on the wrong station could change the whole experiment, even with exactly the same traffic.

On the dashboard, I can follow a decision back to the load, the connected phones and the forecast. I built the interface in React and TypeScript, with a FastAPI backend reading metrics from Prometheus.

The phones and radio links are simulated. I estimated energy use with a power model, so these experiments can't tell us how many watts a physical base station would save.

---

This is my write-up of the part I worked on. The team keeps the source code in a private repository.
