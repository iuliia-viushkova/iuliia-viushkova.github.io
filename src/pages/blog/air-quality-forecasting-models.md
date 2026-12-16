---
layout: ../../layouts/BlogPost.astro
title: "How do atmospheric models predict air pollution?"
publishAt: "2027-03-18T19:00:00+01:00"
category: "ATMOSPHERIC MODELLING"
description: "How emissions, weather, chemistry, transport and observations come together in numerical air-quality forecasts."
readTime: "7 MIN READ"
---
# How do atmospheric models predict air pollution?

An air-quality forecast may show expected concentrations of particulate matter, ozone or nitrogen dioxide several days ahead. But where do those numbers come from?

An atmospheric model does not simply extend yesterday's measurements into tomorrow. It represents processes that move and transform pollutants through the atmosphere, then uses observations to describe the current state as accurately as possible.

## The ingredients of an air-quality forecast

A numerical air-quality model needs several types of information.

**Emissions** describe the pollutants and precursor gases entering the atmosphere from sources such as road traffic, industry, power generation, agriculture, fires and natural processes.

**Meteorology** describes the conditions that control transport and dispersion: wind, temperature, humidity, precipitation, radiation and atmospheric mixing.

**Atmospheric chemistry** represents reactions that create and remove pollutants. Ozone, for example, is not emitted directly in the same way as nitrogen dioxide. It forms through chemical reactions involving precursor gases and sunlight.

**Removal processes** include dry deposition to surfaces and wet removal through precipitation. These processes determine how quickly pollutants leave the atmosphere.

The model combines these components to calculate how atmospheric composition changes over time.

## From equations to a forecast map

The atmosphere is divided into a three-dimensional grid. The model calculates how variables change in each grid cell and how they are transported between cells.

A grid cannot represent every street, building or emission plume. The resolution therefore matters. A regional model may describe broad pollution patterns well but miss sharp concentration differences close to a road or industrial source.

Forecasts also depend on the quality of the input data. If emissions are incomplete or meteorological conditions are poorly represented, the output may be biased even when the numerical model is working as designed.

## Why observations are still needed

Models need an initial description of the atmosphere. This is where observations become important.

Data assimilation combines measurements with model information to create an improved estimate of the current atmospheric state. Observations can come from surface monitoring networks, satellites, aircraft and other sources.

The Copernicus Atmosphere Monitoring Service (CAMS) uses this approach in its global atmospheric composition system. Its global forecasts combine satellite observations with an atmospheric model, while its European regional air-quality products use an ensemble of numerical models <span class="citation">(Copernicus Atmosphere Monitoring Service, 2026)</span>.

Assimilation does not mean that every measurement is inserted into the model unchanged. Observations have different uncertainties, spatial coverage and sampling characteristics. The system needs to account for these differences.

## Why forecasts can disagree

Different models may produce different forecasts for the same day. They can use different emissions inventories, chemical mechanisms, meteorological forecasts, grid resolutions and parameterisations.

Even when models use similar inputs, their representation of atmospheric processes may differ.

For this reason, CAMS provides regional European products based on an ensemble of models rather than relying on one model alone. Comparing model results can help reveal uncertainty and identify situations where forecasts are less robust.

A forecast should therefore be interpreted as an estimate under a set of assumptions, not as a guaranteed future measurement.

## What a model can and cannot tell us

Air-quality models are useful for anticipating regional pollution episodes, examining transport across borders, assessing possible emission scenarios and filling spatial gaps between monitoring stations.

They are less suited to predicting the exact concentration at every street corner, especially when local sources and building effects are not resolved.

A map with many coloured pixels can look precise, but visual detail should not be confused with actual spatial accuracy. The model's grid, input data and validation determine what level of detail is meaningful.

## Forecasts are strongest when evidence is combined

A reliable air-quality assessment brings together measurements, emissions information, meteorology, atmospheric chemistry and model evaluation.

Measurements describe what has been observed. Models help interpret those observations, estimate conditions between stations and explore what may happen next.

Neither replaces the other. The value comes from combining them — and being clear about the uncertainties that remain.

## References

Copernicus Atmosphere Monitoring Service. (2026). *The CAMS system*. Copernicus Atmosphere Watch 2026. [https://atmosphere.copernicus.eu/air-quality/atmosphere-watch/2026/cams-system](https://atmosphere.copernicus.eu/air-quality/atmosphere-watch/2026/cams-system)

European Centre for Medium-Range Weather Forecasts. (2026). *CAMS regional: European air quality analysis and forecast data documentation*. [https://confluence.ecmwf.int/display/CKB/CAMS+Regional%3A+European+air+quality+analysis+and+forecast+data+documentation](https://confluence.ecmwf.int/display/CKB/CAMS+Regional%3A+European+air+quality+analysis+and+forecast+data+documentation)
