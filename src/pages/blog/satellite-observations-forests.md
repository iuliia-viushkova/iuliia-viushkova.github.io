---
layout: ../../layouts/BlogPost.astro
title: "What can satellite observations tell us about forests?"
publishAt: "2027-02-04T00:00:00+01:00"
category: "EARTH OBSERVATION"
description: "Satellites cannot walk through a forest, count every tree or measure every leaf. But they can observe how forests change across large areas — repeatedly and from a rather unusual perspective."
readTime: "5 MIN READ"
---
# What can satellite observations tell us about forests?

*Satellites cannot walk through a forest, count every tree or measure every leaf. But they can observe how forests change across large areas — repeatedly and from a rather unusual perspective.*

Forests are dynamic ecosystems.

They grow, lose biomass, recover after disturbances and respond to environmental conditions. Monitoring these changes is important for understanding ecosystem health, carbon storage, land-use change and biodiversity.

Field measurements remain essential, but they are difficult to collect everywhere. A forest may cover thousands of square kilometres, and visiting every location regularly is simply not practical.

This is where Earth observation becomes useful.

## What does a satellite actually observe?

Earth-observation satellites carry sensors that record electromagnetic radiation reflected or emitted by the Earth's surface.

Different sensors observe different parts of the electromagnetic spectrum and respond to different physical properties.

For forest monitoring, two broad groups are particularly useful:

- **Optical sensors**, which measure reflected sunlight across visible, near-infrared and shortwave-infrared wavelengths.
- **Radar sensors**, which actively transmit microwave signals and measure the energy scattered back towards the satellite.

These systems provide complementary information about vegetation and forest structure.

## Optical observations: looking at reflected light

Optical satellite instruments measure how much sunlight is reflected by the Earth's surface at different wavelengths.

Healthy green vegetation typically absorbs much of the red light used in photosynthesis and reflects strongly in the near-infrared region.

This contrast allows researchers to calculate vegetation indices, such as the Normalized Difference Vegetation Index (NDVI).

NDVI is commonly used to describe vegetation greenness and can help identify broad changes in vegetation conditions.

However, it should not be interpreted as a direct measurement of forest health or biomass.

The signal can be influenced by several factors:

- Cloud cover and atmospheric conditions.
- Seasonal changes in vegetation.
- Soil background.
- Canopy density and structure.
- Shadows and viewing geometry.

Optical observations are therefore useful, but they need careful interpretation.

## Radar observations: observing forests with microwaves

Radar systems use their own transmitted signals rather than relying on sunlight.

This makes them particularly useful for observations at night and under many cloudy conditions.

The radar signal interacts with vegetation, branches, leaves, trunks and the ground. The returned signal depends on several properties, including:

- Vegetation structure.
- Surface roughness.
- Moisture content.
- Radar wavelength.
- Observation geometry.

For example, Sentinel-1 uses synthetic aperture radar (SAR) and provides observations that can support forest disturbance monitoring.

Radar data are not completely unaffected by weather or environmental conditions, however. Moisture changes and other variations can influence backscatter, so a change in signal should not automatically be interpreted as a change in forest structure.

## Why combine optical and radar data?

Each sensor type has limitations.

Optical imagery can provide useful information about vegetation reflectance but may be affected by cloud cover. Radar can provide observations through many cloudy conditions, but interpreting its signal can be more complex.

Combining both can improve monitoring.

<span class="citation">Tang et al. (2023)</span> demonstrated the value of combining Landsat, Sentinel-2 and Sentinel-1 observations for near-real-time monitoring of tropical forest disturbance.

Their study showed that combining optical and radar data improved disturbance detection compared with relying on a single data source.

This is a good example of why Earth observation is not about finding one perfect satellite product. It is about combining different sources of information to answer a particular question.

## What kinds of forest changes can be monitored?

Satellite observations can support several types of analysis.

**Forest disturbance**

Changes associated with logging, fire, storms or other disturbances can produce detectable changes in satellite observations.

**Vegetation dynamics**

Time series of optical observations can help describe seasonal vegetation patterns and longer-term changes.

**Forest biomass**

Satellite data can contribute to estimates of above-ground biomass, especially when combined with field measurements and suitable models.

**Forest recovery**

Repeated observations can help monitor how vegetation responds after disturbance.

<span class="citation">Zhang et al. (2025)</span> reviewed remote-sensing approaches for monitoring forest above-ground biomass dynamics. Their review highlights the value of time-series observations for understanding biomass changes and forest recovery, rather than relying only on estimates from a single date.

## Why field measurements are still necessary

Satellite observations are powerful, but they do not eliminate the need for field data.

For example, a change in optical reflectance could be associated with seasonal vegetation changes, drought, disturbance or differences in observation conditions.

Additional information is needed to distinguish between these possibilities.

Field measurements can provide reference information about tree height, species composition, biomass, canopy structure and other ecological characteristics.

They are particularly important when developing and validating satellite-based estimates.

The relationship between satellite signals and forest properties is not always direct. It depends on the sensor, the forest type, the environmental conditions and the method used to interpret the observations.

## From individual images to environmental monitoring

One satellite image can provide a snapshot of a forest.

A time series can tell a much more interesting story.

Repeated observations make it possible to identify changes, compare different periods and investigate how ecosystems respond to disturbances and environmental conditions.

This is particularly valuable when optical and radar data are combined with meteorological information, field observations and other environmental datasets.

Earth observation is not a replacement for field research. It is a way to extend the spatial and temporal reach of environmental monitoring.

And the best part? We can observe the same forest repeatedly without having to climb every tree.

## References

Stahl, A. T., Andrus, R., Hicke, J. A., Hudak, A. T., Bright, B. C., & Meddens, A. J. H. (2023). Automated attribution of forest disturbance types from remote sensing data: A synthesis. *Remote Sensing of Environment, 285*, 113416. [https://doi.org/10.1016/j.rse.2022.113416](https://doi.org/10.1016/j.rse.2022.113416)

Tang, X., Bratley, K. H., Cho, K., Bullock, E. L., Olofsson, P., & Woodcock, C. E. (2023). Near real-time monitoring of tropical forest disturbance by fusion of Landsat, Sentinel-2, and Sentinel-1 data. *Remote Sensing of Environment, 293*, 113626. [https://doi.org/10.1016/j.rse.2023.113626](https://doi.org/10.1016/j.rse.2023.113626)

Zhang, Y., Zou, Y., & Wang, Y. (2025). Remote sensing of forest above-ground biomass dynamics: A review. *Forests, 16*(5), 821. [https://doi.org/10.3390/f16050821](https://doi.org/10.3390/f16050821)

## **Citation styling**

All in-text references are marked for the same Tiffany treatment:

```
<span class="citation">(Costa et al., 2022)</span>
```

```
.citation {
  color: #5BC0BE;
  font-weight: 500;
}
```

The reference lists remain in normal text colour so the coloured citations stand out in the article body.

**Editorial notes before publication:**

- Article 15 deliberately distinguishes suspicious outliers from genuine extreme events. That is an important scientific distinction worth preserving.
- Article 16 avoids presenting a high correlation coefficient as proof of sensor agreement.
- Article 17 avoids treating NDVI as a direct biomass or forest-health measurement.
- I did not force any INAR acknowledgements into this batch: none of the selected references naturally called for one, and Sinclair's work was not directly relevant to these four topics.
