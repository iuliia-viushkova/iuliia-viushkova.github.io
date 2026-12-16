---
layout: ../../layouts/BlogPost.astro
title: "A strange peak in your data: instrument error or real atmospheric event?"
publishAt: "2027-03-11T19:00:00+01:00"
category: "ENVIRONMENTAL DATA"
description: "How to investigate unusual air-quality measurements without automatically deleting real pollution events or accepting instrument faults."
readTime: "6 MIN READ"
---
# A strange peak in your data: instrument error or real atmospheric event?

You are reviewing an air-quality time series and notice a sudden peak. Most of the measurements are relatively stable, but one value — or perhaps an entire hour — is much higher than the surrounding observations.

Is it an instrument problem? A local emission event? Smoke transported from somewhere else? Or a data-processing mistake?

The difficult part is that all of these explanations are possible. An unusual value is a reason to investigate, not a reason to delete it automatically.

## What counts as an anomaly?

In time-series analysis, an anomaly is an observation or pattern that differs from what would normally be expected. It may be a single extreme value, a sudden step change, a long period of identical readings or an unexpected gap.

Some anomalies are caused by technical problems:

- A sensor may drift as it ages.
- A sampling inlet may become obstructed.
- A flow rate may change.
- A timestamp or unit may be recorded incorrectly.
- A communication failure may create gaps or duplicated values.

But unusual measurements can also represent real atmospheric events. A nearby source, fireworks, cooking emissions, a passing vehicle plume or transported wildfire smoke can produce rapid changes in concentration.

The US Environmental Protection Agency specifically warns that automated quality-control checks can flag real events — including high particulate matter concentrations caused by wildfire smoke — as bad data. Manual review remains important <span class="citation">(U.S. Environmental Protection Agency, n.d.)</span>.

## Start with the measurement, not the algorithm

Before applying an outlier filter, check the basics.

Are the units correct? Are timestamps aligned and expressed in the expected time zone? Did the instrument report a valid flow rate? Were there maintenance activities, power interruptions or changes to the sampling setup?

Then inspect the shape of the time series. A single isolated spike may have a different explanation from a gradual increase over several hours. A flat line can indicate a sensor or communication problem, but it can also occur when a system has limited resolution.

It is useful to compare several variables. If particle number concentration rises while PM₂.₅ mass remains almost unchanged, the event may involve a large number of very small particles. If several pollutants rise together, a broader source or meteorological episode may be involved. These relationships are clues, not definitive diagnoses.

## Look outside the dataset

Environmental measurements rarely make sense in isolation.

Check wind speed and direction, precipitation, relative humidity, temperature and atmospheric stability. Consider nearby activities and known sources. Look at other monitoring stations in the area, satellite products or official air-quality reports where available.

A peak that appears at several stations and coincides with a change in wind direction may indicate a transported pollution plume. A peak recorded by only one low-cost sensor could indicate a local source — or a sensor fault. Additional evidence is needed.

## Why automatic filters can be dangerous

Automated checks are useful for identifying impossible values, sudden changes, repeated readings and other suspicious patterns. They can make quality control more consistent, especially when datasets contain millions of observations.

However, a threshold is not the same as scientific judgement.

If every value above a fixed concentration is removed, the largest pollution episodes may disappear from the final dataset. If every abrupt change is smoothed, short-lived events may be erased. On the other hand, accepting every measurement without review can allow instrument faults to distort an analysis.

A robust workflow should flag suspicious observations, retain the original data and record the reason for any later correction or exclusion. The quality-control decision should remain traceable.

Research on sensor data quality also highlights that errors can arise at different stages, from sensing and transmission to storage and interpretation <span class="citation">(Teh et al., 2020)</span>.

## A practical investigation sequence

When you encounter an unusual value:

1. **Preserve the raw record.** Never overwrite the original measurement.
2. **Check instrument status.** Review flow, diagnostics, maintenance logs and operating conditions.
3. **Check time and units.** Confirm timestamps, averaging periods, conversions and data joins.
4. **Compare related measurements.** Look at nearby stations, other pollutants and meteorological variables.
5. **Investigate possible sources.** Consider local activities and regional transport.
6. **Document the decision.** Mark the observation as valid, invalid, corrected or uncertain, and explain why.

Not every event can be classified with confidence. It is acceptable to retain an uncertainty flag rather than force a binary decision.

## The unusual value may be the most important one

In environmental monitoring, extreme observations are often precisely the events we need to understand. They may reveal a pollution source, a transport episode or a failure in the measurement system.

The goal of quality control is not to make a dataset look smooth. It is to make the data more trustworthy while preserving the environmental information they contain.

## References

Teh, H. Y., Kempa-Liehr, A. W., & Wang, K. (2020). Sensor data quality: A systematic review. *Journal of Big Data, 7*, Article 11. [https://doi.org/10.1186/s40537-020-0285-1](https://doi.org/10.1186/s40537-020-0285-1)

U.S. Environmental Protection Agency. (n.d.). *Quality assurance for air sensors*. [https://www.epa.gov/air-sensor-toolbox/quality-assurance-air-sensors](https://www.epa.gov/air-sensor-toolbox/quality-assurance-air-sensors)
