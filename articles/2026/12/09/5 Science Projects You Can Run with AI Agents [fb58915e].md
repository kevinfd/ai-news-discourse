---
id: "fb58915e5d331392"
title: "5 Science Projects You Can Run with AI Agents"
url: "https://kdnuggets.com/5-science-projects-you-can-run-with-ai-agents"
link: "https://kdnuggets.com/5-science-projects-you-can-run-with-ai-agents"
source: "KDnuggets"
domain: "kdnuggets.com"
source_type: "newsletter"
collector: "rss"
date: "2026-12-09T13:00:00Z"
published_date: "2026-12-09"
collected_at: "2026-12-10T13:05:02Z"
authors: ["Shittu Olumide"]
language: "en"
summary: "Run five weekend projects with Claude Code and open data: hunt for transiting planets in TESS light curves, screen solar cell materials, find the first gravitational wave, measure aftershocks and check your city's warming trend."
tags: []
orgs: ["Anthropic", "Google"]
topics: ["agents & coding", "health & science", "search & media"]
content_source: "fulltext"
word_count: 3215
paywalled: false
image: "https://www.kdnuggets.com/wp-content/uploads/KDN-Shittu-5-Science-Projects-You-Can-Run-with-AI-Agents-scaled.png"
discussion_url: null
score: null
comments: null
community: null
---

# 5 Science Projects You Can Run with AI Agents

KDnuggets · Shittu Olumide · 2026-12-09

5 Science Projects You Can Run with AI Agents
Run five weekend projects with Claude Code and open data: hunt for transiting planets in TESS light curves, screen solar cell materials, find the first gravitational wave, measure aftershocks and check your city's warming trend.
This article gives you five weekend science projects you can run with AI agents. Each one uses open scientific data, from NASA's Transiting Exoplanet Survey Satellite (TESS) to the US Geological Survey (USGS) earthquake catalog, and comes with the agent setup, a starter code snippet to build on and a clear idea of what a real result looks like.
Running a Science Project with an AI Agent
All five projects use the same setup, so let's cover it once. A coding agent is different from a chatbot. You give it a goal, and it writes code, runs it in your terminal, reads the output or error and tries again until the task is done. For science work, that means the agent handles the tedious parts (installing packages, fixing data formats, making plots) while you decide what question to ask and whether the answer makes sense.
This article uses Claude Code, Anthropic's terminal-based coding agent:
# Install Claude Code (macOS or Linux)
curl -fsSL https://claude.ai/install.sh | bash
# Create a folder for your project and start the agent inside it
mkdir planet-hunt && cd planet-hunt
claude
If you prefer another agent, Google's open-source Gemini CLI works the same way, and the prompts in this article carry over.
The most useful habit is writing a short project brief before you start. Claude Code automatically reads a file called CLAUDE.md in your project folder, so put your goal and rules there:
# Project: search TESS data for transiting planets
## Goal
Find periodic dips in the light curve of one star and decide
whether they could be a planet.
## Rules
- Use only public data and say where every file came from.
- Never invent or estimate numbers. If a step fails, say so.
- Save every plot as a PNG and explain what it shows.
- Keep all code in analysis.py so I can rerun it from scratch.
The rules matter more than the goal. An agent that can't find data may quietly make up a plausible-looking result unless you tell it not to, and asking for saved plots gives you something you can check with your own eyes.
Project 1: Hunt for a Transiting Planet in TESS Data
This is the project behind this week's headline, and it is the most exciting one on the list, because every star you look at could hold something nobody has flagged before. NASA's TESS satellite watches large patches of sky for weeks at a time and records each star's brightness every few minutes. That record is called a light curve, and it's all public.
The science: When a planet passes in front of its star, it blocks a tiny fraction of the light, and the light curve shows a small, flat-bottomed dip. If the dip repeats at a regular interval, you may be looking at an orbit. The catch is that stars flicker and spin on their own, so you first "flatten" the light curve to remove those slow changes. Then you run Box Least Squares (BLS), a search that tests thousands of possible orbital periods and reports which one lines up the most dips.
The data and tools: Lightkurve, a community-built Python package for Kepler and TESS data, downloads light curves straight from NASA's archive. Start with a star that already has a known transiting planet, such as Pi Mensae, so you can confirm your pipeline works before pointing it at unknown stars.
import numpy as np
import lightkurve as lk
# 1. Find TESS light curves for one star, processed by NASA's SPOC pipeline
search = lk.search_lightcurve("Pi Mensae", mission="TESS", author="SPOC", exptime=120)
# 2. Download every observing sector and join them into one light curve
lc = search.download_all().stitch()
# 3. Remove the star's slow brightness changes, then drop bright outliers
flat = lc.flatten(window_length=901).remove_outliers(sigma_upper=4, sigma_lower=np.inf)
# 4. Search periods from 1 to 20 days for repeating box-shaped dips
periods = np.linspace(1, 20, 20000)
pg = flat.to_periodogram(method="bls", period=periods, duration=[0.05, 0.1, 0.15, 0.2])
best_period = pg.period_at_max_power
t0 = pg.transit_time_at_max_power
print(f"Period: {best_period:.4f}  Mid-transit: {t0.value:.4f}")
# 5. Stack every orbit on top of each other and save the plot
ax = flat.fold(period=best_period, epoch_time=t0).scatter()
ax.figure.savefig("folded.png")
Step 1 asks NASA's archive for 2-minute data (exptime=120) on your star. Step 2 downloads each TESS observing window, called a sector, and stitch() normalizes and joins them. In step 3, window_length=901 means the flattening looks at 901 data points at a time, about 30 hours of 2-minute data, so it smooths slow stellar changes while leaving shorter transits mostly intact. Outlier removal only clips upward spikes (sigma_lower=np.inf), because clipping downward points would delete the very dips you're looking for.
Step 4 runs BLS over 20,000 trial periods and four trial transit durations, given in days. Step 5 "folds" the data at the best period, stacking every orbit on top of the others so a faint repeating dip becomes clear. We tested this pipeline on a simulated light curve with a planted 6.27-day planet, and it recovered the period correctly. From here, ask your agent to loop it over a list of stars, mask the strongest signal and search again for a second planet, or batch-process a whole sector.
What to look for: A real planet candidate shows dips of the same depth every time, with a flat bottom. Be suspicious of V-shaped dips, or of alternating dips with different depths. Both usually mean two stars eclipsing each other, a common false alarm in transit searches. Check whether your star is already listed as a TESS Object of Interest on ExoFOP. And remember the word candidate: confirming a planet takes follow-up observations from professional telescopes, which is why the next step for anything promising is the citizen science project Planet Hunters TESS, not a press release.
Project 2: Screen Materials for Solar Cells
The second headline is about agents screening materials, and you can run a small version of the same idea in an afternoon. Instead of looking through a telescope, you're looking through a database of calculated crystal structures for ones with the right properties for a job.
The science: Computational screening works like a funnel. You start with every known or predicted material and apply filters until only a short list remains. For a solar cell absorber, two properties matter most. The first is the band gap, the energy needed to free an electron. It decides which colors of light a material can absorb, and the theoretical sweet spot for a single-junction solar cell is around 1.34 eV, according to the Shockley–Queisser limit. The second is energy above the hull, which measures how far a material is from being stable. A value of 0 means stable. Larger values mean it would likely break down into other compounds.
The data and tools: The Materials Project offers free API access to its database, and its Python client, mp-api, needs Python 3.12 or later. Sign up, copy your API key from your dashboard and save it as the environment variable MP_API_KEY. One detail worth knowing: the client's summary search now includes materials from Google DeepMind's GNoME dataset by default, which adds a large number of AI-predicted structures to your search.
from mp_api.client import MPRester
# MPRester reads your free API key from the MP_API_KEY environment variable
with MPRester() as mpr:
    docs = mpr.materials.summary.search(
        band_gap=(1.0, 1.8),            # band gap range in eV, near the solar sweet spot
        energy_above_hull=(0, 0.05),    # stable or nearly stable, in eV per atom
        exclude_elements=["Pb", "Cd", "Hg", "Tl", "As"],  # skip toxic elements
        num_elements=(2, 3),            # simple compounds are easier to make
        fields=["material_id", "formula_pretty", "band_gap",
                "energy_above_hull", "is_gap_direct", "theoretical"],
    )
print(len(docs), "candidates")
# Rank: direct band gaps first, then the most stable materials
docs.sort(key=lambda d: (not d.is_gap_direct, d.energy_above_hull))
for d in docs[:10]:
    print(d.material_id, d.formula_pretty, round(d.band_gap, 2), d.theoretical)
The search call does all the filtering on the Materials Project's servers, so you only download the matches. Each tuple is a minimum and maximum. The fields list asks for just the six properties you need, which keeps the request fast. The sort puts materials with a direct band gap first, since those absorb light more efficiently, and then orders them by stability. The theoretical field tells you whether a material has only been predicted or has actually been made in a lab.
This is where your agent earns its keep. Ask it to add more filters, such as cost or how common each element is in the Earth's crust, compare the results with known solar materials, or plot band gap against stability for the whole list.
What to look for: The interesting results are stable, non-toxic materials with direct band gaps that are still marked as theoretical, since nobody has made them yet. Keep one caveat in mind: these band gaps are calculated with density functional theory, a method known to underestimate band gaps, so real values are often higher. Treat every result as a hypothesis worth reading about, not a discovery.
Project 3: Find the First Gravitational Wave Yourself
The first two projects search for something new. This one reproduces something famous, which makes it a great way to learn how a real detection looks before you go hunting. On September 14, 2015, the two Laser Interferometer Gravitational-Wave Observatory (LIGO) detectors in the United States recorded GW150914, the first gravitational wave ever observed, from two black holes merging. The discovery led to the 2017 Nobel Prize in Physics, and the raw data is free for anyone to download.
The science: A gravitational wave stretches and squeezes space by an incredibly small amount, so the signal is buried deep in detector noise. The trick is to look at how the signal's frequency changes over time. As two black holes spiral together, they orbit faster and faster, so the wave rises in pitch just before they merge. That pattern is called a "chirp." A Q-transform is a type of spectrogram, like the ones used to show birdsong, that is tuned to make short chirps stand out.
The data and tools: The Gravitational Wave Open Science Center (GWOSC) hosts LIGO's public data, and GWpy, a Python package built by the gravitational-wave community, downloads and analyzes it. The GPS timestamps below come from GWpy's own quickstart guide, which marks 32 seconds of data centered on the event.
from gwpy.timeseries import TimeSeries
# 32 seconds of data around GW150914, in GPS seconds
start, end = 1126259446, 1126259478
for ifo in ["H1", "L1"]:  # LIGO Hanford and LIGO Livingston
    # Download public strain data from GWOSC
    data = TimeSeries.fetch_open_data(ifo, start, end)
    # Build a Q-transform spectrogram for the 0.6 seconds around the merger
    qspec = data.q_transform(outseg=(1126259462, 1126259462.6), frange=(20, 500))
    # Plot it on a log frequency axis and save the image
    plot = qspec.plot(figsize=(10, 5))
    ax = plot.gca()
    ax.set_yscale("log")
    ax.set_ylim(20, 500)
    ax.colorbar(label="Normalized energy")
    plot.savefig(f"{ifo}_qtransform.png")
The loop runs the same steps for both detectors, Hanford (H1) and Livingston (L1). fetch_open_data downloads the strain data, which is the measurement of how much space stretched. q_transform does the heavy lifting: it whitens the data (flattening the detector's noise so no single frequency drowns out the rest) and builds the spectrogram. outseg limits the output to the 0.6 seconds around the merger, and frange limits it to 20 to 500 Hz, where this signal lives. We checked the code against GWpy 4.1.0 using a simulated chirp, since our test machine couldn't reach the GWOSC servers.
Once it works, give your agent the next challenge: run the same steps on other events from the GWOSC catalog, or on a random quiet stretch of data, so you learn what "nothing" looks like.
What to look for: A bright, curved streak that rises in frequency and ends abruptly, appearing in both detectors at nearly the same moment. Seeing it in both is the key test, because a real gravitational wave hits every detector, while a local glitch (a truck passing, a mirror vibrating) usually shows up in only one.
Project 4: Measure How Aftershocks Behave
Gravitational waves need special detectors. Earthquakes are recorded all over the world, every day, and the USGS publishes its catalog openly with no API key required. This project uses that catalog to test two of the oldest rules in seismology against a real earthquake sequence.
The science: The first rule is the Gutenberg–Richter law: small earthquakes are far more common than large ones, in a predictable ratio. That ratio is captured by the b-value, which is typically close to 1, meaning each step up in magnitude brings about ten times fewer quakes. The second is Omori's law, which says the aftershock rate falls roughly in inverse proportion to the time since the main shock, so the first day is far busier than the tenth.
The data and tools: ObsPy, a Python toolkit for seismology, can query the USGS catalog directly. This example uses the magnitude 7.1 Ridgecrest earthquake that struck Southern California in July 2019, and looks up its time and location by USGS event ID rather than typing them in by hand.
import numpy as np
from obspy.clients.fdsn import Client
client = Client("USGS")
# Look up the main shock by its USGS event ID
main = client.get_events(eventid="ci38457511")[0]
origin = main.preferred_origin()
# Every quake within 100 km over the next 30 days
cat = client.get_events(
    starttime=origin.time + 60,           # skip the first minute after the main shock
    endtime=origin.time + 30 * 86400,     # 30 days, in seconds
    latitude=origin.latitude,
    longitude=origin.longitude,
    maxradius=0.9,                        # in degrees, roughly 100 km
    minmagnitude=1.0,
)
mags = np.array([ev.preferred_magnitude().mag for ev in cat])
print(len(mags), "aftershocks downloaded")
# Estimate the b-value using only quakes the network reliably catches
mc = 2.5                                   # magnitude of completeness (check this!)
m = mags[mags >= mc]
b = np.log10(np.e) / (m.mean() - (mc - 0.05))
print(f"{len(m)} aftershocks at M{mc}+, b-value = {b:.2f}")
The first get_events call fetches a single event, the main shock, and preferred_origin() gives its official time and location. The second call collects every quake in a circle around it for the next month. ObsPy measures maxradius in degrees, and one degree is about 111 km. Times are in seconds, which is why 30 days is written as 30 * 86400.
The last three lines estimate the b-value with a standard formula from Aki (1965). The - 0.05 adjusts for magnitudes being rounded to one decimal place. The key choice is mc, the magnitude of completeness. Right after a big quake, the network misses many small events because they overlap, so including tiny magnitudes makes the b-value look wrong. We tested the formula on simulated magnitudes built with a b-value of 1 and got 0.97 back.
This is a good place to hand the agent more work. Ask it to plot the number of aftershocks per day on log-log axes to test Omori's law, or to estimate mc from the data instead of guessing.
What to look for: A b-value somewhere near 1, and an aftershock rate that drops steeply and then levels off. If your b-value looks strange, check mc first. Results that differ from published values are usually a data-completeness problem, not a new discovery.
Project 5: Check Your Own City's Warming Trend
The last project is the most personal. Instead of a distant star or a black hole merger, you look at decades of temperatures for the place you live and measure how much it has changed.
The science: Weather is what happens on a given day. Climate is the long-term pattern, and you need decades of data to see it, because a few warm or cold years can swing short-term averages a lot. Most long records come from reanalysis, which combines past weather observations with a weather model to rebuild a complete, consistent history for every point on the map. The best-known reanalysis is ERA5, produced by the European Centre for Medium-Range Weather Forecasts (ECMWF).
The data and tools: Open-Meteo is an open-source weather API. Its README describes a Historical Weather API covering 80 years, free for non-commercial use with no API key, and its own setup docs show it pulls ERA5 data from ECMWF.
import numpy as np
import pandas as pd
import requests
# Daily mean temperature for one location (Berlin here), 1950 to 2025
params = {
    "latitude": 52.52,
    "longitude": 13.41,
    "start_date": "1950-01-01",
    "end_date": "2025-12-31",            # stop at the last complete year
    "daily": "temperature_2m_mean",
    "timezone": "auto",
}
resp = requests.get("https://archive-api.open-meteo.com/v1/archive", params=params, timeout=60)
resp.raise_for_status()
# Turn the JSON into a table and average each year
daily = pd.DataFrame(resp.json()["daily"])
daily["time"] = pd.to_datetime(daily["time"])
annual = daily.groupby(daily["time"].dt.year)["temperature_2m_mean"].mean()
# Fit a straight line through the yearly averages
slope, intercept = np.polyfit(annual.index, annual.values, 1)
print(f"Trend: {slope * 10:+.2f} °C per decade")
The params dictionary is the whole request: a location, a date range and the variable you want. temperature_2m_mean is the daily average air temperature two meters above the ground. Ending at December 31, 2025, matters, because including a partial year would skew the last annual average toward whichever season it covers. The groupby line collapses roughly 28,000 daily values into 76 yearly averages. np.polyfit with degree 1 fits a straight line through them, and multiplying the slope by 10 turns degrees per year into degrees per decade. On simulated data with a planted warming of 0.2 °C per decade, the code returned exactly +0.20.
Swap in your own coordinates, then let your agent extend it: plot the yearly averages with the trend line, compare summers and winters separately, or count how many days per year pass 30 °C.
What to look for: A clear upward trend in most places, with plenty of year-to-year noise around it. Be careful with two traps. Picking a start year that happened to be unusually cold or warm can exaggerate or hide the trend, so try a few start years. And a grid-based dataset like ERA5 smooths over local effects, so your result may not match your nearest weather station exactly. Compare your number with figures from your national weather service before drawing conclusions.
Wrapping Up
This week's headlines show that a coding agent and public data can take a curious amateur surprisingly far. We set up Claude Code with a short project brief, then walked through five weekend projects: searching TESS light curves for transiting planets, screening the Materials Project database for solar cell candidates, finding the GW150914 chirp in LIGO data, measuring aftershock behavior with the USGS catalog, and calculating your own city's warming trend with Open-Meteo.
Each project follows the same pattern. You ask a clear question, the agent writes and runs the code, and you check the result against known science before trusting it. The starter snippets give you a working first step, and the rest is yours to build.
If you're not sure where to start, try Project 3 first. It takes the least setup and has a known answer, so it's the best way to learn how an agent handles real scientific data before you go looking for something nobody has seen.
 
Shittu Olumide is a software engineer and technical writer passionate about leveraging cutting-edge technologies to craft compelling narratives, with a keen eye for detail and a knack for simplifying complex concepts. You can also find Shittu on Twitter.
