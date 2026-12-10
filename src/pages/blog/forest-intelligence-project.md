---
layout: ../../layouts/BlogPost.astro
title: "Forest Intelligence: a personal environmental monitoring project in development"
publishAt: "2027-02-11T00:00:00+01:00"
category: "PERSONAL PROJECT"
description: "A look at my own Forest Intelligence project: a desktop environmental-monitoring application for forest areas in Belgium, currently in development."
readTime: "6 MIN READ"
---
# Forest Intelligence: a personal environmental monitoring project in development

I have recently started working on a personal project called **Forest Intelligence**. The idea is to develop a desktop application for environmental monitoring, with an initial focus on forests in Belgium.

The project is still under development, so there is no finished application to show just yet. At this stage, I am exploring satellite data, building the processing workflow and working out how to turn raw observations into information that can actually be useful.

Why forests? Because they are constantly changing, and satellite observations give us an opportunity to follow those changes over time. We can look at vegetation patterns, possible disturbances and differences between seasons without having to visit every location ourselves.

Of course, satellite data cannot tell us everything about a forest. That is exactly what makes the project interesting: combining different sources of information, understanding their limitations and developing a workflow that produces meaningful results rather than just colourful maps.

## Step 1: define the area and the question

Before selecting satellite imagery, we need to define the area of interest (AOI).

This could be a forest management unit, a protected area, a municipality or a smaller research site. The geometry matters because every subsequent operation depends on it.

The monitoring question matters just as much. For example:

- Has vegetation greenness changed compared with previous years?
- Are there possible signs of canopy disturbance?
- Are changes localised or spread across a larger area?
- Do optical and radar observations show consistent patterns?
- Are the observed changes temporary or persistent?

These are related questions, but they require different indicators and interpretation strategies.

A workflow designed to detect possible disturbances should not automatically claim to assess biodiversity, ecological quality or forest health. Those are broader concepts that require additional evidence.

## Step 2: collect satellite observations

Two useful sources for a first implementation are Sentinel-2 and Sentinel-1.

Sentinel-2 provides multispectral optical observations. These can be used to calculate vegetation indices, compare seasonal patterns and identify changes in spectral reflectance.

Sentinel-1 provides synthetic aperture radar observations. Because radar does not depend on sunlight and can acquire data through cloud cover, it can help maintain a more consistent observation record when optical imagery is unavailable.

The two datasets are complementary, not interchangeable. They measure different physical properties and should be processed accordingly.

For example, a Sentinel-2 NDVI value and a Sentinel-1 backscatter value cannot simply be treated as two versions of the same vegetation measurement. Their relationship needs to be considered in the context of the sensor physics and the environmental conditions.

## Step 3: preprocess before analysing

This is where a large part of the actual work happens.

For optical imagery, preprocessing may include:

- Selecting appropriate acquisition dates.
- Applying cloud and cloud-shadow masks.
- Checking atmospheric correction and product level.
- Clipping data to the area of interest.
- Ensuring consistent spatial resolution and projection.

For radar imagery, the workflow may include:

- Selecting suitable acquisition modes and polarisations.
- Applying orbit information and calibration.
- Removing border noise where appropriate.
- Applying terrain correction.
- Checking acquisition geometry and temporal consistency.

The exact steps depend on the data products and the research objective. A processing chain should be documented rather than treated as a black box.

If two images are not comparable, a sophisticated model will not magically make them comparable. It may simply produce a sophisticated-looking mistake.

## Step 4: calculate indicators and compare observations

Once the data are prepared, we can calculate indicators.

For optical imagery, NDVI is a useful starting point. Other indices may be relevant depending on the question, such as indices designed to highlight moisture-related or burn-related changes.

For radar, backscatter time series can help identify changes in scattering behaviour. The interpretation depends on vegetation structure, moisture, acquisition geometry and other factors.

A useful monitoring system should not rely on a single image or a single threshold. It should compare observations over time and account for normal seasonal variation.

For example, a decrease in vegetation greenness between summer and winter is not necessarily a sign of forest disturbance. A comparison between equivalent periods in different years is often more informative.

Combining optical and radar time series can improve disturbance monitoring, as demonstrated in research using Landsat, Sentinel-2 and Sentinel-1 observations <span class="citation">(Tang et al., 2023)</span>.

## Step 5: distinguish a signal from an explanation

Suppose a section of forest shows a sudden change in its satellite indicators.

What happened?

Possibilities include logging, storm damage, fire, drought, seasonal effects, changes in soil or vegetation moisture, or even a processing artefact.

A satellite-derived indicator can flag an area for further investigation. It does not necessarily identify the cause.

Automated forest disturbance attribution is an active research area, with methods designed to distinguish different disturbance types from remote sensing observations <span class="citation">(Stahl et al., 2023)</span>. Nevertheless, classification results depend on training data, local conditions and validation.

For this reason, a useful monitoring workflow should preserve the distinction between:

1. **Observation:** what changed in the data?
2. **Indicator:** which metric suggests a change?
3. **Interpretation:** what might explain it?
4. **Validation:** what independent evidence supports that explanation?

This distinction is important for any environmental monitoring system, whether it uses satellite imagery, ground sensors or machine learning.

## Step 6: produce something people can use

The final output should not be a folder containing hundreds of satellite images.

A practical desktop workflow could produce:

- A map showing the selected area of interest.
- A time series of selected vegetation and radar indicators.
- A map of locations with potential changes.
- A short summary of the observations and their limitations.
- Exportable tables and geospatial layers for further analysis.

The goal is traceability. A user should be able to understand which observations were used, how they were processed and why an area was flagged.

Forest biomass monitoring illustrates why this matters. Satellite-based estimates can provide valuable information about changes over time, but biomass estimation involves more than interpreting a single vegetation index. Different sensors, models and reference datasets contribute different pieces of evidence <span class="citation">(Zhang et al., 2025)</span>.

## What comes next?

The first version of Forest Intelligence is best approached as a modular workflow rather than one enormous application.

A sensible development sequence is:

1. Area-of-interest selection and data discovery.
2. Sentinel-2 acquisition and preprocessing.
3. Basic vegetation indicators and time-series comparison.
4. Sentinel-1 integration.
5. Potential disturbance detection.
6. Maps, reports and export functions.
7. Validation against independent information.

Each module should be testable on its own. This makes it easier to identify processing errors and improve the system without rebuilding everything from scratch.

The long-term ambition is to make environmental observations easier to explore and interpret. Not to replace fieldwork, forestry expertise or ecological assessment, but to help identify where further attention may be useful.

A forest monitoring system should not pretend to know more than its data can tell it. It should make the evidence easier to inspect.

### References

Stahl, A. T., Andrus, R., Hicke, J. A., Hudak, A. T., Bright, B. C., & Meddens, A. J. H. (2023). Automated attribution of forest disturbance types from remote sensing data: A synthesis. *Remote Sensing of Environment, 285*, 113416. [https://doi.org/10.1016/j.rse.2022.113416](https://doi.org/10.1016/j.rse.2022.113416)

Tang, X., Bratley, K. H., Cho, K., Bullock, E. L., Olofsson, P., & Woodcock, C. E. (2023). Near real-time monitoring of tropical forest disturbance by fusion of Landsat, Sentinel-2, and Sentinel-1 data. *Remote Sensing of Environment, 293*, 113626. [https://doi.org/10.1016/j.rse.2023.113626](https://doi.org/10.1016/j.rse.2023.113626)

Zhang, Y., Zou, Y., & Wang, Y. (2025). Remote sensing of forest above-ground biomass dynamics: A review. *Forests, 16*(5), 821. [https://doi.org/10.3390/f16050821](https://doi.org/10.3390/f16050821)
