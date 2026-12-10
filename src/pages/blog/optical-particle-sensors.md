---
layout: ../../layouts/BlogPost.astro
title: "What optical particle sensors actually measure"
publishAt: "2027-01-17T00:00:00+01:00"
category: "INSTRUMENTATION"
description: "An optical particle sensor does not look at a particle and read its mass. It detects light — and then uses physics and calibration to estimate what was in the air."
readTime: "4 MIN READ"
---
# What optical particle sensors actually measure

*An optical particle sensor does not look at a particle and read its mass. It detects light — and then uses physics and calibration to estimate what was in the air.*

Optical particle sensors are widely used in indoor air-quality monitoring, environmental research and low-cost sensor networks.

They are attractive because they are relatively compact, provide frequent measurements and can be deployed in places where reference-grade instruments would be too expensive or impractical.

But understanding what they actually measure is essential if we want to interpret their data correctly.

## The basic principle: light scattering

Most optical particle sensors use a light source, such as a laser or LED, to illuminate particles passing through a measurement volume.

When a particle crosses the light beam, it scatters some of the incident light. A detector collects part of this scattered light and converts it into an electrical signal.

The signal contains information about the particle, particularly its optical properties and approximate size.

The exact measurement principle depends on the instrument design.

## Optical particle counters

An optical particle counter (OPC) detects individual particles.

Each particle passing through the measurement volume produces a light signal. The instrument analyses the signal and assigns the particle to a size category, or bin.

The result can be presented as a particle number concentration or a size distribution.

For example, an instrument might report the number of particles detected in several size ranges, such as 0.3–0.5 µm, 0.5–1.0 µm and 1.0–2.5 µm.

The available size ranges depend on the instrument.

An important limitation is that an OPC measures an **optical-equivalent diameter**, not necessarily the particle's geometric diameter.

The relationship between scattered light and particle size depends on the refractive index, shape and other optical properties of the particle.

## Photometers and nephelometers

Not every optical sensor counts individual particles.

Photometers and nephelometers measure light scattered by an ensemble of particles. Instead of producing a count for each particle, they measure the combined optical signal from the aerosol population.

This signal can then be related to a mass concentration using a calibration relationship.

The distinction is important:

- An OPC can provide information about individual particle counts and size bins.
- A photometer or nephelometer measures an ensemble scattering signal.
- A reported PM mass concentration is generally an estimate derived from the optical response and calibration.

<span class="citation">Hagan and Kroll (2020)</span> explain the differences between these sensor types and show how aerosol properties influence their response.

## How does a sensor turn light into PM₂.₅?

This is where assumptions enter the measurement.

To estimate particle mass from an optical signal, the instrument needs information about particle size and properties such as density and refractive index.

In simplified terms, the sensor uses a calibration relationship based on particles with known characteristics.

But real atmospheric and indoor aerosols are not always similar to the calibration aerosol.

A sensor calibrated using one type of aerosol may respond differently when exposed to another aerosol with a different size distribution, shape or composition.

<span class="citation">Hagan and Kroll (2020)</span> used a physics-based approach to demonstrate how differences in particle size distribution, relative humidity and optical properties can contribute to errors in estimated mass concentration.

This does not mean optical sensors are useless. It means that their outputs should be interpreted with an understanding of the aerosol and the instrument.

## What can an optical sensor miss?

Every instrument has a measurement range.

Many low-cost optical particle counters have limited sensitivity to very small particles. Depending on the instrument, particles below a few hundred nanometres may not be detected reliably.

This is particularly important when studying ultrafine particles.

A low-cost PM₂.₅ sensor should therefore not be treated as a substitute for a condensation particle counter or another instrument designed for nanoparticle measurements.

Optical sensors can also be affected by:

- Relative humidity and hygroscopic particle growth.
- Changes in aerosol refractive index.
- Particle shape and density.
- Variations in sample airflow.
- Contamination of the optical chamber.
- Concentrations outside the instrument's intended operating range.

These limitations are discussed in detail by <span class="citation">Hagan and Kroll (2020)</span>.

## Why co-location and calibration matter

Before using a low-cost optical sensor for a research campaign, it is useful to compare it with a suitable reference instrument.

This is often done through **co-location**: the instruments sample air from the same environment over the same period.

The comparison can reveal systematic differences, response delays and changes in performance under different environmental conditions.

Calibration should also be considered in relation to the intended application. A sensor used in a kitchen may encounter a different aerosol mixture from one used in an office or an outdoor urban environment.

<span class="citation">Higgins et al. (2024)</span> reviewed the use of low-cost sensors for indoor air-quality monitoring and highlighted the importance of measurement strategy, sensor placement, calibration and activity records when interpreting indoor pollution sources.

## The sensor is not the whole measurement

A particle sensor produces data, but it does not automatically produce an accurate description of the environment.

Good measurements require a suitable instrument, appropriate calibration, knowledge of the measurement principle and enough contextual information to interpret the results.

Optical particle sensors are valuable tools, especially when high temporal resolution and multiple measurement locations are needed.

The key is to understand what the instrument detects — and what it estimates.

Because sometimes the most important question is not what the sensor says, but how it arrived at that number.

## References

Hagan, D. H., & Kroll, J. H. (2020). Assessing the accuracy of low-cost optical particle sensors using a physics-based approach. *Atmospheric Measurement Techniques, 13*, 6343–6355. [https://doi.org/10.5194/amt-13-6343-2020](https://doi.org/10.5194/amt-13-6343-2020)

Higgins, C., Kumar, P., & Morawska, L. (2024). Indoor air quality monitoring and source apportionment using low-cost sensors. *Environmental Research: Communications, 6*, 012001. [https://doi.org/10.1088/2515-7620/ad1cad](https://doi.org/10.1088/2515-7620/ad1cad)
