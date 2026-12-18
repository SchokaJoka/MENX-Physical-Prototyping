# DI Plaza Infoscreen — how it works

## What you built (the one-liner)
A **kinetic LED information screen** for the DI Space. It's a motorized RGB-LED matrix (two 64×64 panels side by side = **128×64 pixels**) driven by a Raspberry Pi that **autonomously** shows three live things as pixel art:
- 🕐 **the current time** (clock)
- 🌦️ **the weather** (today + tomorrow, from MeteoSwiss)
- 🚆 **live SBB train departures** (from the Swiss transport API)

No buttons, no interaction — it fetches fresh data on its own and refreshes forever.

## Where your work sits vs. what you reused
This repo is a **fork** of Waveshare's LED-matrix library ([README.md:9-14](README.md#L9-L14)). That's an important thing to say in the presentation so it's clear what's yours:

- **Reused as-is (not your code):** the low-level "driver" that actually lights up the LEDs and pushes pixels to the panels (`example/Rasberry-Pi/lib/` and `include/`). This is hard, timing-sensitive hardware code — you stand on it, you didn't rewrite it.
- **Your own work:** the three displays and the live-data integrations — **weather**, **train**, and the combined **plaza-info** screen, all in [example/Rasberry-Pi/examples-api-use/](example/Rasberry-Pi/examples-api-use/).

## The three programs
There are actually three versions, which is a nice story arc for a presentation (two building blocks → one final product):

1. **weather-demo** — just the weather, as animated pixel-art icons. ([weather-demo.cc](example/Rasberry-Pi/examples-api-use/weather-demo.cc))
2. **train-demo** — just the SBB departure board with a little animated steam train. ([train-demo.cc](example/Rasberry-Pi/examples-api-use/train-demo.cc))
3. **plaza-info** — **the actual installation**: weather + trains + clock all on one screen. ([plaza-info.cc](example/Rasberry-Pi/examples-api-use/plaza-info.cc))

You run the final one with `sudo ./plaza-info LUZ`.

## How plaza-info is structured (the technical heart)

This is the part worth understanding well, because it's the clever bit. The screen must **never freeze** while it waits for the internet. The solution is **three things running at the same time** (threads):

```
Raspberry Pi
├─ Weather worker thread  → fetches MeteoSwiss every 10 minutes
├─ Train worker thread    → fetches SBB every 30 seconds
└─ Main draw loop         → redraws the screen ~20×/second, forever
```

- The two **worker threads** go to the internet, get data, and drop it into a shared box (`AppState`). ([plaza-info.cc:577-629](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L577-L629))
- The **main loop** never touches the internet. It just grabs whatever's currently in the box and draws it. ([plaza-info.cc:1076-1098](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L1076-L1098))
- A **mutex** (lock) makes sure the threads don't read/write the shared box at the same instant and corrupt it.

**Why this matters (say this out loud in the talk):** because fetching is separated from drawing, a slow or failed network request never makes the display stutter. The clock keeps ticking and the train keeps animating even if the weather API is down — in that case it just shows an error label in that corner instead of crashing.

### Screen layout (128×64)
- **Clock** — big font, centered across the top.
- **Left panel (pixels 0–63)** — weather: "HEUTE" (today) and "MORGEN" (tomorrow), each with an animated icon and temperature. ([plaza-info.cc:1109-1132](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L1109-L1132))
- **Right panel (pixels 64–127)** — up to 4 upcoming train departures: destination, time, platform. It toggles between showing the **departure time** and any **delay** (in red) every ~10 seconds. ([plaza-info.cc:1134-1182](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L1134-L1182))
- **Bottom** — a little **pixel-art steam train** that drives across the screen once every 15 minutes (on xx:00/15/30/45), alternating direction each time. ([plaza-info.cc:1184-1199](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L1184-L1199))

## Two nice engineering details worth mentioning

**1. The weather fetch is heavily optimized.** MeteoSwiss publishes forecasts as **country-wide CSV files** that are megabytes big. Downloading the whole thing every 10 minutes would choke the Pi. So the code pipes the download straight through `awk`, which filters to just your location's rows and **stops early** the moment it's past the data it needs — cutting transfer from megabytes down to kilobytes. ([DEVELOPER_GUIDE.md:56-59](DEVELOPER_GUIDE.md#L56-L59), [plaza-info.cc:220-226](example/Rasberry-Pi/examples-api-use/plaza-info.cc#L220-L226))

**2. No heavy libraries.** The train data comes back as JSON, and rather than pull in a big JSON library, the code parses it "by hand" by scanning for the fields it wants (`"to":`, `"departure":`, `"platform":`, `"delay":`). Keeps the program small and fast on the Pi. ([DEVELOPER_GUIDE.md:135-143](DEVELOPER_GUIDE.md#L135-L143))

## The animations
The weather icons aren't static pictures — they're drawn pixel-by-pixel every frame with little animations: the **sun's rays flash**, **clouds drift** left-right, **rain and snow scroll** downward, **lightning double-flashes**. ([DEVELOPER_GUIDE.md:87-97](DEVELOPER_GUIDE.md#L87-L97)) This is what makes it feel alive rather than like a static poster.

## The "kinetic / motorized" part
The README describes the whole thing as a *motorized* installation, with a **Pi ⇄ Arduino link** driving the physical motion ([README.md:127-131](README.md#L127-L131)). Worth being honest in the talk: **that Arduino/motor code is not in this repository** — this repo is the *screen software* (the Pi side). The physical motion / mounting was the Physical Engineering side of the team (Nina, Eve). So if someone asks "where's the motor code," the answer is: it's a separate Arduino side; this repo is the display + live-data brain.

## Team split (from the README)
- **Physical Engineering:** Nina Flütsch, Eve Steiger
- **Development (this repo):** Apisana Senthilrajan, Joel Kammermann

---

## A 30-second version you could open the presentation with
> "We built an autonomous LED info-screen for the DI Space. It's two 64×64 LED panels driven by a Raspberry Pi, showing the time, the local weather, and live SBB train departures as animated pixel art. Under the hood, the network fetching runs on separate background threads so the display never freezes — the clock keeps ticking even if an API is slow. We built the whole data-and-display layer ourselves on top of an open-source LED driver, and optimized the weather fetch so we pull kilobytes instead of megabytes each cycle."
