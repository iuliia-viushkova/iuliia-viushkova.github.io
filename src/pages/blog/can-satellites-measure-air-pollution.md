---
layout: ../../layouts/BlogPost.astro
title: "Can satellites measure air pollution?"
publishAt: "2027-03-14T19:00:00+01:00"
category: "EARTH OBSERVATION"
description: "What instruments such as Sentinel-5P TROPOMI can tell us about atmospheric pollution — and why satellite columns are not the same as street-level concentrations."
readTime: "7 MIN READ"
---
# Can satellites measure air pollution?

A satellite image can reveal a plume of nitrogen dioxide over an industrial region or show how atmospheric pollution changes across national borders. It is tempting to interpret these images as maps of the air people breathe at street level.

But satellite instruments do not usually measure surface concentration directly. They observe radiation, and scientists use the measured signal to retrieve information about the atmosphere.

Understanding this distinction is essential when working with satellite air-quality products.

## What does a satellite actually observe?

Instruments such as TROPOMI aboard the European Space Agency's Sentinel-5P satellite measure sunlight that has been reflected or scattered by the Earth's atmosphere and surface. Different gases absorb radiation at characteristic wavelengths.

By analysing these spectral features, retrieval algorithms estimate the amount of a gas in the atmospheric column. For nitrogen dioxide (NO₂), a common satellite product is the **tropospheric vertical column density**: an estimate of the total amount of NO₂ in a vertical column through the troposphere, expressed per unit area.

This is not the same as a concentration measured in micrograms per cubic metre at breathing height.

A satellite column includes information from different altitudes. To relate it to surface-level pollution, scientists need additional information about the vertical distribution of the gas, meteorology, emissions and atmospheric chemistry.

## Why satellites are so useful

Ground-based monitoring stations provide detailed measurements at specific locations. Satellites offer a much broader view.

They can help identify regional patterns, compare pollution across borders, observe changes over time and detect large emission-related features. This is especially valuable in places where ground monitoring networks are sparse.

TROPOMI has made it possible to observe several atmospheric trace gases at relatively high spatial resolution compared with earlier satellite instruments. Its observations are widely used in atmospheric research and air-quality applications.

## From a column to the air near the ground

The relationship between a satellite column and surface concentration is not fixed.

A high column can result from pollution distributed through a deep atmospheric layer, while a relatively shallow polluted layer near the surface may produce a different column signal. Boundary-layer height, wind, sunlight, cloud cover and the vertical profile of emissions all influence the relationship.

Retrieval algorithms also depend on assumptions about surface reflectivity, clouds, aerosols and the atmospheric state. These assumptions introduce uncertainty.

A 2026 European assessment compared TROPOMI NO₂ retrievals with ground-based remote-sensing observations, including MAX-DOAS and Pandora measurements. It identified important sources of uncertainty in the retrieval process and showed why validation is necessary before interpreting satellite products quantitatively <span class="citation">(Cifuentes et al., 2026)</span>.

## Why validation matters

Satellite products should be compared with independent observations. These may include ground-based spectrometers, air-quality monitoring stations, aircraft measurements and atmospheric model simulations.

The comparison needs to account for differences in what each system measures. A satellite pixel represents an area and an atmospheric column; a roadside monitor samples air at a particular location and height. They are not interchangeable observations.

Researchers therefore use spatial and temporal matching, quality flags and retrieval uncertainty estimates when evaluating satellite products.

## Satellites do not replace monitoring stations

A satellite can reveal where atmospheric pollution is distributed over a large region. A ground station can provide continuous measurements at a specific site, often with a much finer time resolution.

Combining the two can be more informative than relying on either source alone. Satellite observations add spatial context, while surface measurements help evaluate what is happening where people live and work.

The most accurate interpretation is not that satellites photograph air pollution. They measure radiation from which atmospheric information can be retrieved — and that information becomes much more useful when combined with independent observations and a clear understanding of uncertainty.

## References

Cifuentes, F., Eskes, H., Piters, A., Gomez, J., Douros, J., Pinardi, G., Friedrich, M. M., Dammers, E., Gebetsberger, M., & Boersma, K. F. (2026). Uncertainty assessment of TROPOMI NO₂ over Europe using ground-based remote sensing observations. *Atmospheric Measurement Techniques, 19*, 2437–2477. [https://doi.org/10.5194/amt-19-2437-2026](https://doi.org/10.5194/amt-19-2437-2026)

van Geffen, J., Eskes, H., Compernolle, S., Pinardi, G., Verhoelst, T., Lambert, J.-C., Sneep, M., ter Linden, M., Ludewig, A., Boersma, K. F., & Veefkind, J. P. (2022). Sentinel-5P TROPOMI NO₂ retrieval: Impact of version v2.2 improvements and comparisons with OMI and ground-based data. *Atmospheric Measurement Techniques, 15*, 2037–2060. [https://doi.org/10.5194/amt-15-2037-2022](https://doi.org/10.5194/amt-15-2037-2022)
