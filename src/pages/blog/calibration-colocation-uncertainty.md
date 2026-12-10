---
layout: ../../layouts/BlogPost.astro
title: "Calibration, co-location and measurement uncertainty"
publishAt: "2027-01-31T00:00:00+01:00"
category: "SENSOR CALIBRATION"
description: "Two sensors placed next to each other can measure the same air and still report different numbers. That does not necessarily mean one of them is broken."
readTime: "5 MIN READ"
---
# Calibration, co-location and measurement uncertainty

*Two sensors placed next to each other can measure the same air and still report different numbers. That does not necessarily mean one of them is broken.*

Environmental monitoring increasingly uses networks of low-cost sensors. They make it possible to collect measurements across many locations, observe local variations and build datasets with high spatial and temporal resolution.

But there is an important question: how do we know whether the measurements are reliable?

This is where calibration, co-location and uncertainty become essential.

## What does calibration mean?

Calibration establishes the relationship between an instrument's response and a reference value.

For example, a low-cost sensor may produce an electrical signal that needs to be converted into a concentration of particulate matter or a gas.

The relationship between that signal and the reported concentration can depend on several factors:

- Sensor design and manufacturing variability.
- Temperature and relative humidity.
- Particle composition and size distribution.
- Interfering gases or other environmental conditions.
- Sensor age and changes in performance over time.

A calibration developed under one set of conditions may not perform equally well under another.

<span class="citation">Hayward et al. (2024)</span> reviewed biases and correction approaches for low-cost air-quality sensors, highlighting the importance of understanding their comparability and measurement limitations.

## What is co-location?

Co-location means placing two or more instruments close together so that they sample approximately the same air under similar environmental conditions.

A low-cost sensor can be operated alongside a reference instrument, allowing their measurements to be compared over time.

This helps identify systematic differences and evaluate how the sensor responds under real-world conditions.

For example, a sensor might consistently report higher PM₂.₅ concentrations than the reference instrument. A calibration relationship may help correct this bias.

However, the comparison should not be limited to one concentration level or a short period of time.

Environmental conditions change. A useful co-location period should capture a representative range of temperatures, humidity levels and pollution concentrations.

## How long should co-location last?

There is no universal duration.

Levy <span class="citation">Zamora et al. (2023)</span> investigated different co-location periods for low-cost air-quality sensors, ranging from one day to several months.

Their results showed that the required period depended on sensor type and environmental conditions. They also found that calibration periods covering a representative range of conditions could perform better than longer periods that did not capture the relevant variability.

This is a useful practical lesson: the quality of the calibration data matters just as much as their quantity.

A few weeks of measurements covering different conditions may be more informative than a longer period dominated by very similar conditions.

## Calibration is not the same as validation

These two activities are closely related but serve different purposes.

**Calibration** develops or adjusts the relationship between the sensor response and a reference measurement.

**Validation** evaluates how well that relationship performs using data that were not used to develop it.

For example, a calibration model may be developed using one part of a co-location dataset and evaluated using another part.

This helps reveal whether the calibration describes general sensor behaviour or simply fits the observations used during its development.

It is also important to consider whether the validation data represent the conditions under which the sensor will eventually be deployed.

## What does measurement uncertainty tell us?

No measurement is perfectly exact.

Measurement uncertainty describes the range of values that can reasonably be associated with a measurement, considering the available information and relevant sources of variability.

For low-cost environmental sensors, uncertainty can arise from:

- Sensor-to-sensor variability.
- Calibration model performance.
- Environmental cross-sensitivities.
- Instrument drift.
- Reference instrument uncertainty.
- Differences between calibration and deployment conditions.

<span class="citation">Hayward et al. (2024)</span> discuss how these factors influence the comparability of low-cost sensor measurements.

A useful calibration report should therefore provide more than a correlation coefficient.

It may include bias, mean absolute error, root mean square error, regression diagnostics and information about the conditions covered by the evaluation.

A high correlation does not automatically mean that two instruments agree closely. They may follow the same trends while consistently reporting different concentrations.

## What happens when sensors are deployed across a network?

A sensor that performs well next to a reference station may behave differently at another location.

This can happen because of local environmental conditions, different pollution sources or changes in the sensor's operating environment.

It is therefore important not to assume that one calibration automatically applies to every sensor and location.

Levy <span class="citation">Zamora et al. (2023)</span> demonstrate why calibration periods should reflect the environmental conditions expected during deployment.

Long-term evaluations also show that sensor performance and uncertainty need to be considered throughout the monitoring period, not only during initial setup <span class="citation">(Bigi et al., 2024)</span>.

## Trustworthy data require more than a calibration equation

Calibration is an important part of environmental monitoring, but it is not a one-time guarantee of accuracy.

Good practice includes documenting the reference instrument, co-location conditions, calibration period, validation procedure, uncertainty and any changes in sensor performance.

Low-cost sensors can provide valuable information, especially when used in dense monitoring networks. Their greatest strength is often the ability to observe spatial and temporal patterns that would be difficult to capture with a small number of reference stations.

The goal is not to make every sensor behave like a perfect reference instrument.

It is to understand what the sensor can measure, quantify its limitations and communicate the reliability of the resulting data.

## References

Bigi, A., Mueller, M., Grange, S. K., Ghermandi, G., & Hueglin, C. (2024). Long-term evaluation of commercial air quality sensors: An overview from the QUANT (Quantification of Utility of Atmospheric Network Technologies) study. *Atmospheric Measurement Techniques, 17*, 3809–3833. [https://doi.org/10.5194/amt-17-3809-2024](https://doi.org/10.5194/amt-17-3809-2024)

Hayward, I., Martin, N. A., Ferracci, V., Kazemimanesh, M., & Kumar, P. (2024). Low-cost air quality sensors: Biases, corrections and challenges in their comparability. *Atmosphere, 15*(12), 1523. [https://doi.org/10.3390/atmos15121523](https://doi.org/10.3390/atmos15121523)

Levy Zamora, M., Buehler, C., Datta, A., Gentner, D. R., & Koehler, K. (2023). Identifying optimal co-location calibration periods for low-cost sensors. *Atmospheric Measurement Techniques, 16*, 169–179. [https://doi.org/10.5194/amt-16-169-2023](https://doi.org/10.5194/amt-16-169-2023)
