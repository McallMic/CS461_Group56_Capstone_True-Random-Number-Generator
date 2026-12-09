# Design

## Overview
TRNG for <partner> [requirements.md](/docs/requirements.md): a noise source, conversion of the noise source to raw bits, raw bits used to create random values. These values are then processed through statistical testing to confirm sufficient entropy/randomness. We may add additional aspects as we decide on our project direction during winter term.

## Architecture
![C4 context diagram](<../Basic_context_diagram_for_TRNG.png>)
- Once the full scope decision about deliverables is made in winter term, more detailed project architecture will exist.

## Interfaces
- As the team is focused on research for the time being, there hasn't been a decision made about what interfaces to use for the TRNG (this will likely come up in our scope discussion during early winter term).

## Data
- As the team is focused on research for the time being, there hasn't been a decision made about what data model to use for the TRNG (this will likely come up in our scope discussion during early winter term).

## Deployment
- Subject to change once the project scope is finalized:
Our walking skeleton will run the TRNG pipelines end-to-end on a sample dataset from a given noise source. The team will publish the code and run instructions through GitHub. [Name] owns the [Workstation, account, or environment], and [project partner] agreed to this target on [date]. [If the real-data run uses one workstation: person outside the team] will run it there and report the results in [GitHub issue or run log].

## Open questions
- What will our finalized project scope be during winter term?
- Will we create an application for the TRNG(s), or focus on health tests?

## Deferred decisions
- TRNG application: focused on research for the time being; later will decide if there will be a use case for the TRNG other than just generating values (ex: procedural video game environment generation, cryptography, etc.)
- Noise source selection - started with just tracking mouse movements; see case study below for more possibilities

<br>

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
- **Source of randomness:** The pulse length varies slightly because of electrical noise, component tolerances, and temperature.
- **Extracting bits:** Keep the **least significant bit** of each measured pulse length and send the bits to the digitization step (a laptop).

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

(See <Entropy Research>[entropy_estimation_background.md](/docs/entropy_estimation_background.md) for more detailed information on this process) 

---

## What we measure

| Metric | What it tells us |
|---|---|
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
   - One binary file of about 1,000,000 bits per source, with an attached note on the collection conditions for each

3. **Analysis script**
   - A script that runs the tests on every data file and outputs the results in a consistent format

4. **Completed results table**
   - The table above, filled in for all four sources

5. **Written analysis (1–2 pages)**
   - Which source performed best and why
   - Biases or problems found in each source
   - Which source we would recommend for a TRNG and why

