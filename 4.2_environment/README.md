
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)

Most Impactful Recommendation: Google should publish audited, facility-level hourly location-based emissions and PUE data for Waltham Cross while deploying carbon-aware workload shifting during high-intensity South East England grid hours. Because air-cooled chillers increase electrical draw during warm weather on a transmission-constrained London grid, pairing transparent site telemetry with time-shifted compute directly reduces physical fossil generation rather than relying solely on contractual renewable matching.

---

## 2) Case A — Data‑centre operator: Google Waltham Cross Data Centre (Global Infrastructure UK Ltd)

### 2.1 What they report (energy, carbon by scope, water)

Energy consumption & fleet PUE: Total corporate energy use reached 44.0 million MWh in 2025—including 42.4 million MWh at data centres alone (up from 30.6 million MWh in 2024)—driven by a 37% year-over-year surge in electrical load, while Google maintained a fleet-wide average Power Usage Effectiveness (PUE) of 1.09 (using 83% less overhead energy than the industry average) (Google 2026 Environmental Report; WaterLens; AI Energy Statistics).

Physical location-based Scope 2 emissions climbed 36.9% year-over-year to 15,148,700 tCO₂e in 2025 (up from 11,067,100 tCO₂e in 2024 and 9,085,700 tCO₂e in 2023), whereas contractual market-based Scope 2 edged down to 2,815,000 tCO₂e (from 2,898,600 tCO₂e in 2024)—a 5.4× gap that kept combined operational emissions (Scope 1 + market-based Scope 2) at 2,901,100 tCO₂e, down 2% year-over-year (Alphabet FY2025 Assurance Letter; Tracenable; Fello AI).

Google has not published metered water usage or a WUE figure for Waltham Cross. Instead, it discloses that the site uses advanced air-cooling rather than evaporative cooling to limit water consumption to domestic (staff/sanitary) use (Google Waltham Cross)

### 2.2 LB vs MB in practice (2–4 sentences)

At Google’s Waltham Cross site in Hertfordshire, location-based (LB) Scope 2 accounting reflects the physical carbon intensity of the Great Britain grid supplying the facility—which independent grid-average modelling puts at roughly 112,000 tCO₂e per year on ~578 GWh—whereas market-based (MB) accounting reflects Google’s UK clean-energy contracts, such as its Shell Energy Europe supply agreement targeting near 95% carbon-free energy in 2026. Because contractual procurement and annual renewable coverage can drive MB figures toward zero without changing which power plants physically run on the local grid, MB reflects purchasing strategy rather than physical grid reality. Consequently, LB is the right view for engineering choices because it only drops when teams cut compute energy use, deploy workloads in lower-carbon grid regions, or schedule flexible jobs during cleaner hours. Google Cloud Carbon Footprint makes this split directly actionable by dual-reporting both Scope 2 views (alongside Scope 1 and Scope 3) in its console and BigQuery exports—estimating Scope 2 LB from hourly grid emission factors (with Google’s London europe-west2 region averaging 75% hourly CFE in 2025) while estimating Scope 2 MB from annual government factors incorporating Google’s renewable energy purchases (reporting europe-west2 Scope 2 MB as zero under its renewable coverage).   


### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)

Siting Google’s facility at Waltham Cross in Hertfordshire highlights the core tension between low-latency connectivity and physical grid decarbonisation: positioning the campus on London’s northern edge serves latency-sensitive financial, enterprise, and sovereign AI workloads near dense fibre hubs, whereas co-locating closer to renewable generation in northern Britain would lower physical location-based carbon intensity but add transmission latency (GOV.UK).

---

## 3) Case B — Digital platform: Netflix

### 3.1 What’s public (policies, metrics)

Direct emissions fell 24% year-over-year to 38,379 tCO₂e in 2025 (down from 50,488 tCO₂e in 2024 and 51,487 tCO₂e in 2019), driven by replacing diesel generators and fleet vehicles with clean mobile power and EVs (Netflix 2025 ESG Report).

Physical location-based Scope 2 emissions edged up to 41,284 tCO₂e in 2025 (vs. 40,684 tCO₂e in 2024), whereas market-based Scope 2 was 160 tCO₂e (vs. 0 tCO₂e in 2024)—a 258× gap achieved by matching electricity across offices, studios, and Open Connect edge servers with 258,639 MWh of Energy Attribute Certificates (EACs) (Netflix 2025 ESG Report; Sustainability Reports).

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)

Netflix’s infrastructure splits into two distinct workload tiers: latency-sensitive, real-time video delivery handled by Open Connect edge caching servers embedded inside local ISP networks, and compute-heavy backend batch processing on AWS—most notably transcoding source titles into hundreds of adaptive-bitrate video files alongside offline recommendation precomputation and analytics (Netflix Tech Blog; AWS Builder Center)

### 3.3 Water awareness (3–5 sentences)

Netflix does not operate first-party hyperscale data centres—relying instead on Amazon Web Services (AWS) for cloud compute and ISP-embedded Open Connect appliances for video delivery—and currently discloses no corporate water consumption or Water Usage Effectiveness (WUE) figures in its ESG reporting. Although AWS maintains a low fleet-wide average WUE of 0.12 L/kWh, its reliance on direct evaporative cooling during the hottest hours of the year (roughly 10% of annual hours) means Netflix’s cloud workloads still contribute to indirect peak-day water withdrawal spikes in water-stressed basins.

---

## 4) Two concrete recommendations (≈150–200 words total)

Netflix should make carbon- and water-aware scheduling the default for asynchronous AWS video encoding and analytics—automatically routing batch jobs to low-carbon, low-water-stress regions and surplus renewable hours with zero impact on real-time Open Connect playback. In parallel, Netflix should extract region-level location-based emissions alongside the newly released AWS Sustainability Console water withdrawal metrics to publish granular Scope 3 cloud carbon and water disclosures in its next ESG report.
---
Netflix should accelerate the rollout of AV1 with Film Grain Synthesis (FGS) across the remaining 70% of its streaming traffic not yet using AV1 and cap default bitrates to device screen resolution, cutting Open Connect and downstream ISP data transfer by 25–65% with no loss in perceived visual quality. Simultaneously, Netflix should configure its AWS orchestration layer to automatically route non-urgent recommendation model training and catalog analytics to low-carbon regions (such as Oregon us-west-2 or Ireland eu-west-1) while publishing region-level location-based emissions and AWS water consumption in its next ESG report.

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  

Case A — Data-Centre Operator (Google & Waltham Cross, UK)
Google (2026). Google 2026 Environmental Report (FY2025 corporate energy, Scope 1/2/3 emissions, and water disclosures).
https://sustainability.google/files/google-2026-environmental-report.pdf
Google Data Centers. Waltham Cross, United Kingdom (air-cooling design, off-site waste-heat recovery, and Shell Energy Europe 24/7 CFE agreement).
https://datacenters.google/locations/waltham-cross/
Google Data Centers. Efficiency (12-month trailing PUE reporting policy).
https://datacenters.google/efficiency/

Case B — Digital Platform (Netflix)
Netflix (2026). 2025 Environmental, Social & Governance Report (Scope 1, Scope 2 LB/MB, Scope 3, EACs, and SBTi targets).
https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf
Netflix TechBlog. Netflix Streaming: More Energy-Efficient Than Breathing? (Open Connect edge caching and streaming energy breakdown).
https://netflixtechblog.com/netflix-streaming-more-energy-efficient-than-breathing-57658d47b9fd
Netflix TechBlog (2025). AV1 — Now Powering 30% of Netflix Streaming & AV1 @ Scale: Film Grain Synthesis, The Awakening (AV1 + FGS bitrate reductions).
https://netflixtechblog.com/av1-now-powering-30-of-netflix-streaming-02f592242d80
https://netflixtechblog.com/av1-scale-film-grain-synthesis-the-awakening-ee09cfdff40b
International Energy Agency (IEA). The carbon footprint of streaming video: fact-checking the headlines (data-centre vs. ISP network and TV playback energy share).
https://www.iea.org/commentaries/the-carbon-footprint-of-streaming-video-fact-checking-the-headlines

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.


