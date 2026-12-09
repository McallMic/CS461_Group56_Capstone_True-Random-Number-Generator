# Design

## Overview
TRNG for <partner> [requirements.md](/docs/requirements.md): a noise source, conversion of the noise source to raw bits, raw bits used to create random values. These values are then processed through statistical testing to confirm sufficient entropy/randomness.

## Architecture
![C4 context diagram](<../Basic context diagram for TRNG.pdf>)
- Will update once full TRNG is finalized

## Interfaces
- Will update once full TRNG is finalized

## Data
- Will update once full TRNG is finalized

## Deployment
- Subject to change once full TRNG is finalized:
Our walking skeleton will run the TRNG pipelines end-to-end on [Sample dataset] in [workstation or environment]. The team will publish the code and run instructions through GitHub. [Name] owns the [Workstation, account, or environment], and [project partner] agreed to this target on [date]. [If the real-data run uses one workstation: person outside the team] will run it there and report the results in [GitHub issue or run log].

## Open questions
- Will the noise source the TRNG uses change? Currently implementing mouse movements.
- What further statistical tests will we implement to check the validity of the TRNG?

## Deferred decisions
- Will update once full TRNG is finalized

# Case Study: Comparing Simple Noise Sources for a TRNG

## What the case study is about

This case study will comprise of feeding our TRNG from three simple and accessible noise sources and measure how much entropy each one provides.

The three sources are:

1. **An oscillator**: timing jitter from a timer circuit
2. **Mouse movements**: small variations in how a person moves a mouse
3. **Audio**: electronic noise picked up by a laptop microphone

We also include a **software pseudo-random number generator (PRNG)** as a control.

We want to answer:

- Which source produces the most entropy per bit?
- Which source produces random bits the fastest?
- Are there visible biases or patterns in any of the sources?


---

## The noise sources

### 1. Oscillator (timing jitter)

- **Setup:** Build a timer as an astable oscillator and connect its output to an Arduino (or equivalent device). The Arduino measures the length of each pulse in microseconds.
- **Source of randomness:** The pulse length varies slightly because of electrical noise, component tolerances and temperature.
- **Extracting bits:** Keep the **least significant bit** of each measured pulse length and send the bits to digitization step (a laptop).

### 2. Mouse movements

- **Setup:** A Python script records the mouse position and a timestamp for every movement event while a person moves the mouse freely for several minutes.
- **Source of randomness:** Small, unpredictable variations in human hand movement and timing.
- **Extracting bits:** Keep the **least significant bit** of each change along x/y axis, marking each time gap between events.

### 3. Audio (microphone noise)

- **Setup:** Record several minutes of audio from the laptop microphone in a quiet room, at 16-bit resolution.
- **Source of randomness:** Electronic (thermal) noise in the microphone and audio circuitry, plus faint background sound.
- **Extracting bits:** Keep the **least significant bit** of each audio sample.

### Control: Software PRNG

- **Setup:** Generate bits with Python's `random` module
- **Purpose:** It has no physical randomness. It's fully deterministic, dictated by its seed, but it should still pass the statistical tests.

---

## Methodology

- **Same extraction rule for every source:** take the least significant bit only.
- **Raw data only:** no post conditioning before testing
- **Same amount of data:** collect about **1,000,000 bits** from each source.
- **Record collection time** used to calculate source speed.
- **Record conditions:** room temperature, background noise level, who moved the mouse and in what manner, etc

---

## What we measure

| Metric | What it tells us |
|---|---|---|
| Bias (what % of the bitstring is 1's) | Should be close to 50% for a good source |
| Entropy estimate | How much "real randomness" each bit contains |
| Serial correlation | Whether each bit depends on the previous one |
| Speed (bits/sec) | How fast (practical) the source is |
| Entropy rate| The ultimate single quantity by which to compare the sources |


### Results table (to fill in)

| Source | Bits collected | Time (s) | Speed (bits/s) | % of 1s | Entropy estimate | Serial correlation | Entropy rate |
|---|---|---|---|---|---|---|---|
| Oscillator | | | | | | | |
| Mouse movements | | | | | | | |
| Audio (microphone) | | | | | | | |
| PRNG (control) | | | | | | | |

---


## Deliverables

1. **Data-collection scripts/pipeline tools**
   - Arduino for measuring the oscillator pulse lengths
   - Python mouse-movement logger
   - Python audio recorder and bit extractor
   - Python PRNG generator (control)

2. **Raw data files**
   - One binary file of about 1,000,000 bits per source, with an attatched note on the collection conditions for each

3. **Analysis script**
   - A script that runs the tests on every data file and outputs the results in a consistent format

4. **Completed results table**
   - The table above, filled in for all four sources

5. **Written analysis (1–2 pages)**
   - Which source performed best and why
   - Biases or problems found in each source
   - Which source we would recommend for a TRNG and why

