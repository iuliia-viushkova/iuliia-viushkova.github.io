---
layout: ../../layouts/BlogPost.astro
title: "From raw measurements to a useful time series"
publishAt: "2027-01-28T00:00:00+01:00"
category: "ENVIRONMENTAL DATA"
description: "An instrument can collect thousands of measurements per day. Turning them into a dataset that can actually be trusted is a different task."
readTime: "4 MIN READ"
---
# From raw measurements to a useful time series

*An instrument can collect thousands of measurements per day. Turning them into a dataset that can actually be trusted is a different task.*

Environmental monitoring often produces large amounts of data.

A particle counter may record measurements every second. A meteorological station may collect temperature, humidity, wind speed and pressure at regular intervals. A network of low-cost sensors can generate several parallel datasets from different locations.

But raw data are not automatically ready for analysis.

Before creating graphs, calculating averages or developing models, it is important to understand what the dataset contains — and what might be wrong with it.

## Start with the timestamps

Time is one of the most important variables in environmental monitoring.

Measurements collected by different instruments may use different time zones, sampling intervals or timestamp formats.

For example, one instrument may record data every second, another every minute and a third every ten minutes.

Before combining these datasets, their timestamps need to be interpreted consistently.

Important checks include:

- Are all timestamps in the same time zone?
- Are daylight-saving changes handled correctly?
- Are there duplicate timestamps?
- Are measurements recorded at regular intervals?
- Do the instruments use the same time reference?
- Are there unexplained gaps?

These details may sound administrative, but a time-zone error can shift an entire measurement campaign and produce misleading comparisons.

<span class="citation">Faybishenko et al. (2022)</span> describe these challenges in their quality assurance and quality control framework for meteorological time series, including the harmonisation of datasets collected at different frequencies.

## Missing values: what happened to the data?

Missing values are common in environmental monitoring.

They may occur because of:

- Instrument downtime.
- Power interruptions.
- Communication failures.
- Data storage problems.
- Maintenance and calibration.
- Sensor replacement.

A missing value should not automatically be replaced with an average.

The appropriate treatment depends on the length of the gap, the variable being measured and the purpose of the analysis.

For example, linear interpolation may be reasonable for a short gap in a slowly changing variable under suitable conditions. It may be inappropriate for a rapidly changing particle concentration during a short emission event.

<span class="citation">Ottosen and Kumar (2019)</span> compared several approaches for detecting outliers and filling gaps in low-cost air-quality measurements. Their work illustrates why data-cleaning procedures should be selected with the characteristics of the measurement series in mind.

## Outliers: errors or real environmental events?

One of the most interesting challenges is deciding what to do with an unusual measurement.

Imagine a particle concentration that suddenly increases by an order of magnitude.

Possible explanations include:

- A real emission event.
- A change in ventilation.
- A nearby pollution source.
- Instrument malfunction.
- A temporary communication or processing error.

An unusually high value is not necessarily a bad value.

This distinction is important because removing genuine pollution events can distort the dataset and lead to incorrect conclusions.

A sensible approach is to flag suspicious observations and investigate them using additional information, such as instrument status, neighbouring measurements, meteorological conditions and activity records.

<span class="citation">Faybishenko et al. (2022)</span> discuss the distinction between outliers, extreme observations and potentially erroneous data as part of environmental time-series quality control.

## Resampling and aggregation

Environmental datasets are often collected at different time resolutions.

For example, a particle counter may produce one measurement every second, while temperature is recorded every minute.

Resampling can help bring these datasets onto a common time axis.

However, aggregation changes the information available.

A one-minute average may be useful for identifying general trends, but it can hide short particle concentration peaks that lasted only a few seconds.

The choice of temporal resolution should therefore depend on the research question.

It is useful to retain the original measurements and create separate processed datasets for specific analytical purposes.

## Keep the processing transparent

A good data-processing workflow should make it possible to understand what happened to the original observations.

For example, it should document:

1. Which observations were retained.
2. Which values were flagged for review.
3. Which measurements were excluded and why.
4. Whether missing values were filled.
5. Which aggregation or resampling procedures were applied.
6. Which units and time conventions were used.

The original data should remain distinguishable from any processed version.

This makes it easier to reproduce the analysis and understand how processing decisions may have influenced the results.

## A graph is not proof of data quality

A smooth time series may look convincing, but visual appearance alone does not demonstrate that the data are reliable.

Likewise, a sudden spike is not automatically an error.

Quality assurance and quality control should be treated as part of the scientific measurement process, not as a cosmetic step performed before plotting.

Environmental datasets are valuable because they represent real systems that change over time. Our job is not to make the data look perfect. It is to understand their limitations and preserve as much meaningful information as possible.

## References

Faybishenko, B., Versteeg, R., Pastorello, G., Dwivedi, D., Varadharajan, C., & Agarwal, D. (2022). Challenging problems of quality assurance and quality control (QA/QC) of meteorological time series data. *Stochastic Environmental Research and Risk Assessment, 36*(4), 1049–1062. [https://doi.org/10.1007/s00477-021-02106-w](https://doi.org/10.1007/s00477-021-02106-w)

Ottosen, T. B., & Kumar, P. (2019). Outlier detection and gap filling methodologies for low-cost air quality measurements. *Environmental Science: Processes & Impacts, 21*, 701–713. [https://doi.org/10.1039/C8EM00593A](https://doi.org/10.1039/C8EM00593A)
