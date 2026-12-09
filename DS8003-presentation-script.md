# DS8003 Group 9: Presentation script

Predictive Maintenance of Aircraft Engines. Tuesday 8 December, 6:45 pm. Hard stop at 15 minutes.

The script runs about 14:15, which leaves a short buffer. It is written to be spoken at a normal pace (about 130 words a minute). You don't need to memorise it word for word: learn the key numbers and the hand-off lines, and say the rest in your own words.

## Timing plan

| # | Slide | Time | Starts at | Presenter |
|---|---|---|---|---|
| 1 | Title and work distribution | 1:00 | 0:00 | ___ |
| 2 | The problem | 1:30 | 1:00 | ___ |
| 3 | Data sources | 1:30 | 2:30 | ___ |
| 4 | Architecture | 1:30 | 4:00 | ___ |
| 5 | Tools: how and why | 2:00 | 5:30 | ___ |
| 6 | WHEN: Insights 1 and 2 (NASA) | 2:00 | 7:30 | ___ |
| 7 | WHAT: Insights 3 and 4 (FAA) | 1:45 | 9:30 | ___ |
| 8 | The bridge: Insight 5 | 1:30 | 11:15 | ___ |
| 9 | Lessons learned and next steps | 1:00 | 12:45 | ___ |
| 10 | Questions | 0:30 | 13:45 | ___ |
| | **Total** | **14:15** | | |

Checkpoints: by **5:30** you should be on slide 5 (Tools); by **9:30** on slide 7 (WHAT). If you are behind, shorten slide 5 to one sentence per tool.

---

## Slide 1: Title and work distribution

**Time:** 1:00 (starts at 0:00, about 102 words)  
**Presenter:** ___

**On screen:** Project title, the question in one line, and four cards showing who did what.

### Say this

> Good evening, everyone. We are Group 9, and our project is Predictive Maintenance of Aircraft Engines.
>
> Quickly, how we split the work. Suhail built our Docker environment, downloaded the data, loaded it into HDFS and wrote the MapReduce statistics job. Impana built the Spark transformations, the two Iceberg tables and their tests, the Spark SQL insight queries and the charts. Toqa worked on [Toqa's part], and Aashi worked on [Aashi's part].
>
> Our project asks two simple questions about jet engines: when does an engine start to wear out, and what actually fails in real fleets? Let me start with why that matters.

**Key numbers:** None. Just the names and roles.

**Hand-off to next slide:** "Let me start with why that matters."

---

## Slide 2: The problem

**Time:** 1:30 (starts at 1:00, about 183 words)  
**Presenter:** ___

**On screen:** Left: how engines are maintained today, and the goal. Right: our three questions, WHEN, WHAT and BRIDGE.

### Say this

> Today, airlines maintain engines in one of two ways. The first is a fixed schedule: a part is replaced after a set number of hours, whether it is worn or not. That is safe, but it throws away healthy service life. The second is fixing a fault after it appears. That uses the full life of the part, but the problem is found late, sometimes in flight, which means disrupted flights and grounded aircraft.
>
> Our goal is the middle path: condition-based maintenance. We act when the engine's own data says it is wearing out.
>
> We broke this into three questions. WHEN: how early does wear show up in the sensors an engine already carries? We answer that with NASA's simulated engine data. WHAT: which parts fail in real fleets, at what age, and are they caught at inspection or in flight? For that we use real FAA defect reports. And the BRIDGE: these two datasets share no engine IDs, so we linked them through a common vocabulary, the engine section, meaning fan, compressor, combustor or turbine. Both of our tables carry that column.

**Key numbers:** Three questions: WHEN (NASA), WHAT (FAA), BRIDGE (engine_section).

**Hand-off to next slide:** "So let's look at the two datasets."

---

## Slide 3: Data sources

**Time:** 1:30 (starts at 2:30, about 177 words)  
**Presenter:** ___

**On screen:** NASA C-MAPSS card on the left with the four subsets; FAA Service Difficulty Reports card on the right.

### Say this

> We used two open datasets, about 1.8 million raw records in total.
>
> On the left is NASA C-MAPSS: simulated turbofan engines run until they fail. Each row is one flight cycle, one takeoff and landing, with 21 sensor readings. That gives 265,256 rows across 709 engines. Seven of the 21 sensors stay flat the whole time, so 14 sensors actually carry a wear trend. The data comes as four experiments. FD001 and FD003 fly in one operating condition, FD002 and FD004 in six. FD001 and FD002 have one fault, in the high-pressure compressor; FD003 and FD004 can also have a fan fault.
>
> On the right are the FAA Service Difficulty Reports: real defect reports filed by mechanics and operators from 2000 to 2025. That's about 1.5 million reports in 26 yearly files. We kept the engine reports, JASC codes 7100 to 8099, which leaves 70,522 reports.
>
> Two data quality issues: only 26 percent of engine reports record part hours, and 15,470 narratives have line breaks inside quotes, so Spark has to read the files in multi-line mode.

**Key numbers:** 265,256 rows | 709 engines | 14 of 21 sensors useful | 1.5M FAA reports | 70,522 engine reports | 26% have part hours

**Hand-off to next slide:** "Here is how we processed all of this."

---

## Slide 4: Architecture

**Time:** 1:30 (starts at 4:00, about 163 words)  
**Presenter:** ___

**On screen:** The pipeline diagram: sources, HDFS, MapReduce and Spark, Iceberg, Spark SQL, results.

### Say this

> Here is our pipeline, from left to right. Everything runs in Docker on one laptop: a Hadoop namenode and datanode for HDFS, and a Spark master and worker.
>
> PowerShell scripts download the raw NASA and FAA files and load them into HDFS under /raw, about 676 megabytes.
>
> From there, two paths read the data. On top, MapReduce, using Hadoop Streaming with a Python mapper and reducer, makes one pass over the raw lines to produce dataset statistics. Below, Spark cleans and labels the data. It computes remaining useful life, finds the flight regimes, and maps FAA codes to engine sections.
>
> Spark writes two Apache Iceberg tables in HDFS, engine_cycles and sdr_reports. That's our lakehouse. Spark SQL then runs six insight queries on those tables. The results go two ways: back into the lakehouse as Iceberg tables, which is the dashed arrow, and out as files that feed our charts.
>
> The dashed box at the bottom, Neo4j, Elasticsearch and Graph RAG, is future work.

**Key numbers:** 4 Docker containers | ~676 MB in HDFS | 2 Iceberg tables | 6 insight queries

**Hand-off to next slide:** "Now, why we picked each of these tools."

---

## Slide 5: Tools: how and why

**Time:** 2:00 (starts at 5:30, about 223 words)  
**Presenter:** ___

**On screen:** Four cards: HDFS + MapReduce, Spark, Iceberg, Spark SQL. Each shows what we used it for, why, and a line of our code.

### Say this

> Each tool does the job it is best at. About thirty seconds each.
>
> HDFS and MapReduce: one pass over the 38 raw files to count rows, reports per year and empty fields. The mapper emits a key like "sum, reports per year, 2019" and the reducer adds them up. Counting is simple and parallel, so it suits MapReduce, and it gave us a first look at data quality.
>
> Spark is where the real transformation happens. It parses the files and computes remaining useful life with a window function: the engine's last cycle minus the current cycle, capped at 125. It also finds the six flight regimes and maps JASC codes to engine sections. We chose Spark because it handles 1.5 million rows in parallel, reads multi-line CSV, and has window functions.
>
> Apache Iceberg: both tables are versioned on HDFS. Every write is a snapshot, so we can time travel. For example, the table had 20,631 rows before an insert and 33,727 after, and we can query either version. Our two sources change separately but have to be queried together, and Iceberg writes are atomic.
>
> Spark SQL runs six queries with rolling windows, percentiles and joins. Our questions are aggregations, and Spark SQL reads Iceberg directly. The code line at the bottom right is our alarm rule, which I'll explain on the next slide.

**Key numbers:** 38 raw files | RUL cap 125 | 6 regimes | 20,631 to 33,727 rows (time travel) | alarm = 3 standard deviations

**Hand-off to next slide:** "The code line at the bottom is our alarm rule, which brings us to the first question."

---

## Slide 6: WHEN: Insights 1 and 2 (NASA)

**Time:** 2:00 (starts at 7:30, about 269 words)  
**Presenter:** ___

**On screen:** Top strip: how we spot wear. Left: flights of warning per sensor (FD001). Right: 0% versus 99-100% for engines flying in six conditions. Plain-words boxes at the bottom.

### Say this

> Now the first question: WHEN does an engine start to wear? Think of a car making a strange noise weeks before it breaks down. Engines do the same, in their sensor readings.
>
> The strip at the top is how we spot it. Each engine is compared with its own first 30 flights, when it is healthy. We smooth each sensor over 10 flights, and a flag goes up when it drifts more than three times its usual wobble away from normal. The warning time is the number of flights between that flag and the failure.
>
> Insight 1, on the left, is the 100 engines in FD001. Four pressure and temperature sensors around the compressor, Ps30, phi, P30 and T50, flagged every single engine, about 35 to 40 flights before it failed. The two speed sensors in grey warned even earlier, 57 and 65 flights, but they missed 22 to 34 percent of engines, so they can't be trusted. Catching every engine matters more than catching some early.
>
> Insight 2, on the right, is our strongest finding. In FD002 and FD004 the engines fly in six different conditions: high, low, fast and slow. It's like checking someone's heart rate while they switch between sleeping and running. The numbers jump so much that you can't see a real problem. With the raw readings, our check caught zero percent of engines. When we compared each reading only with readings from the same flight condition, it caught 99 to 100 percent. Ps30 gave 39 to 45 flights of warning. The method didn't change. Adding context took us from catching nothing to catching everything.

**Key numbers:** First 30 flights = healthy | flag at 3x usual wobble | Ps30 40 flights, 100% of engines | speed sensors 57-65 but miss 22-34% | raw 0% vs same-condition 99-100% | Ps30 39-45 flights, T50 and BPR 27-42

**Hand-off to next slide:** "So the sensors can tell us WHEN. Next: WHAT actually breaks in real planes."

---

## Slide 7: WHAT: Insights 3 and 4 (FAA)

**Time:** 1:45 (starts at 9:30, about 230 words)  
**Presenter:** ___

**On screen:** Left: what breaks and how old the part was. Right: where each problem was found. Plain-words boxes at the bottom.

### Say this

> Now the second question: WHAT actually breaks in real planes? This comes from the 70,522 real FAA engine reports written by mechanics.
>
> Insight 3, on the left, shows how old the part was, in hours of use, when the problem was reported. The hottest parts break first. Turbine parts had problems at about 3,100 hours, with damaged blades and worn bearings. Combustor parts at about 4,200 hours, with cracks. Compressors come next at about 9,000 hours, with stalls and blade damage. The cool parts at the front, the fan and the inlet, lasted much longer: around 19,000 and 30,000 hours. In plain words, heat wears parts out fastest, a bit like a stove burner wears out faster than the kitchen cabinet. One caveat: only about a quarter of reports record the hours.
>
> Insight 4, on the right, shows where each problem was discovered. Compressor problems were found in flight 49 percent of the time, the highest of any section. The compressor sits deep inside the engine where nobody can see it, so the crew notices it mid-flight, for example as a stall. Fan and inlet problems were mostly caught on the ground at inspection, 65 and 83 percent, because a mechanic can see a damaged fan blade just by walking around the plane. Damage you can see gets caught on the ground. Damage hidden inside shows up in the air.

**Key numbers:** 70,522 reports | turbine 3,129 h | combustor 4,180 h | compressor 8,976 h | fan 19,321 h | inlet 30,271 h | compressor 49% in flight | inlet 83% at inspection

**Hand-off to next slide:** "Now we put the two answers together."

---

## Slide 8: The bridge: Insight 5

**Time:** 1:30 (starts at 11:15, about 202 words)  
**Presenter:** ___

**On screen:** NASA says: 39-47 flights of warning. FAA says: 54% found in flight. The fan comparison, the so-what, and a caveat.

### Say this

> This is where we put the two datasets together. They share no engine IDs, so we joined them on the engine section column that both tables carry.
>
> On the left, NASA says: when a compressor is wearing out, sensor Ps30 warns 39 to 47 flights ahead, in all four NASA subsets.
>
> On the right, FAA says: in real planes, 54 percent of compressor problems were found in flight, not at inspection. That's out of 3,192 reports where we know when the problem was found. On the last slide it was 49 percent of all reports; 54 is the same thing with the unrecorded ones left out.
>
> Compare the fan. It also gets 45 to 47 flights of warning, but only 28 percent is found in flight, because you can see fan damage at inspection.
>
> So what? The warning exists, but it isn't being used. If airlines watched Ps30, adjusted for flight conditions, they could find compressor problems in the hangar instead of in the air. That is maintenance by condition, not by the calendar.
>
> One honest caveat: the NASA engines are simulated and the link is by engine section, not by individual engine. So this shows the opportunity, not exact real-world numbers.

**Key numbers:** Compressor: 39-47 flights warning, 54% in flight (3,192 reports) | Fan: 45-47 flights, 28% in flight | 49% vs 54% = with/without unrecorded

**Hand-off to next slide:** "Finally, what we learned along the way."

---

## Slide 9: Lessons learned and next steps

**Time:** 1:00 (starts at 12:45, about 143 words)  
**Presenter:** ___

**On screen:** Four lessons on the left, future work on the right.

### Say this

> Four lessons.
>
> First, read the raw data first. Multi-line narratives, trailing spaces and a readme with the wrong row count all broke our first, naive parsers.
>
> Second, context beats the algorithm. The same alarm rule went from 0 to 100 percent detection just by normalising per flight regime.
>
> Third, pick the right tool for each job: MapReduce counts, Spark parses, Iceberg versions, SQL answers.
>
> Fourth, a shared vocabulary can link data that has no common keys. engine_section joined NASA and FAA, but only at section level.
>
> For future work, we would build the Neo4j knowledge graph from our proposal, add Elasticsearch over the free-text narratives, and use Graph RAG to answer the bridge question in plain language. We would also try the larger N-CMAPSS dataset, 7.6 million rows of real flight profiles, and replace our fixed alarm rule with a learned remaining-useful-life model.

**Key numbers:** 4 lessons | N-CMAPSS 7.6M rows

**Hand-off to next slide:** "To sum up..."

---

## Slide 10: Questions

**Time:** 0:30 (starts at 13:45, about 36 words)  
**Presenter:** ___

**On screen:** Closing slide with the one-line takeaway and team names.

### Say this

> To sum up: sensors give about 40 cycles of warning, yet half of real compressor problems are still found in flight. That gap is the opportunity for predictive maintenance.
>
> Thank you. We're happy to take questions.

**Key numbers:** 40 cycles | half found in flight

**Hand-off to next slide:** Open for questions.

---

## Likely questions and short answers

- **Why Iceberg and not plain Parquet files?** Iceberg adds snapshots (time travel), schema evolution without rewriting data, and atomic writes, so a failed job never leaves a half-written table.
- **Why cap remaining useful life at 125?** Early in an engine's life there is no wear signal, so the true RUL of 300 is indistinguishable from 200. Capping at 125 is the standard practice for C-MAPSS.
- **How did you find the 6 flight regimes?** Rounding the three operating settings (altitude, Mach number, throttle) gives exactly six combinations in FD002 and FD004.
- **How are NASA and FAA linked if they share no IDs?** Through engine_section. NASA fault modes map to compressor and fan; FAA JASC codes map to inlet, fan, compressor, combustor, turbine. The link is per section, not per engine.
- **Why is the fan matched by text?** There is no JASC code for the fan alone, so fan reports are found with a text rule that looks for the word fan in the report.
- **Why did raw sensors detect 0% of engines in FD002 and FD004?** Each flight condition shifts the sensor values far more than wear does, so the baseline standard deviation is huge and drift never crosses 3 standard deviations. Normalising per regime removes that shift.
- **Is 40 cycles of warning enough?** A cycle is one flight, so for an aircraft that flies several short flights a day it is on the order of one to two weeks: enough time to schedule an inspection.
- **What would you do with more time?** The Neo4j graph and Graph RAG from our proposal, the larger N-CMAPSS dataset, and a learned RUL model.
- **Why MapReduce if you also had Spark?** Simple counts over raw lines are a natural MapReduce job and gave a quick data-quality check before parsing; Spark was used where we needed joins, windows and multi-line CSV.

## Rehearsal tips

1. Do one full run with a timer, in Presenter View (Alt+F5). Note where you run over.
2. Each presenter practises their own slides plus the hand-off line into the next person's slide.
3. Say the numbers slowly; they are the evidence. Point at the chart while you say them.
4. If time is short on the day, drop detail on slide 5 (Tools), never on slides 6 to 8 (the insights).
