---
layout: ../../layouts/BlogPost.astro
title: "Optical and radar remote sensing: two different ways of observing the Earth"
publishAt: "2027-02-07T00:00:00+01:00"
category: "REMOTE SENSING"
description: "When we look at a satellite image, it is tempting to think that the satellite simply takes a photograph of the landscape. Sometimes that is approximately what happens. But some satellites do not rely on sunlight at all...."
readTime: "4 MIN READ"
---
# Optical and radar remote sensing: two different ways of observing the Earth

When we look at a satellite image, it is tempting to think that the satellite simply takes a photograph of the landscape. Sometimes that is approximately what happens. But some satellites do not rely on sunlight at all. Instead, they send out their own signals and measure what comes back.

This distinction is especially important when monitoring forests, vegetation and land-use change. Two of the most widely used approaches are optical remote sensing and synthetic aperture radar (SAR). They observe the same landscape, but they do not measure the same things.

## Optical sensors: measuring reflected sunlight

Optical satellite sensors measure electromagnetic radiation reflected or emitted by the Earth's surface in different spectral bands. For vegetation monitoring, the most useful bands often include visible red and near-infrared wavelengths.

Healthy green vegetation absorbs much of the incoming red light for photosynthesis, while leaf structures reflect a relatively large proportion of near-infrared radiation. This contrast allows us to calculate vegetation indices such as the Normalised Difference Vegetation Index (NDVI):

[\
NDVI = \frac{NIR-Red}{NIR+Red}\
]

The result is a dimensionless value that can help describe vegetation greenness and changes in canopy conditions.

A common example is the European Space Agency's Sentinel-2 mission, which provides multispectral imagery designed for land monitoring. Its data can be used to examine vegetation patterns, seasonal changes, agricultural land and forest disturbance.

However, optical imagery has a rather obvious limitation: clouds. If a cloud covers the area of interest, the satellite cannot directly observe the surface beneath it in the optical image. Shadows, haze, atmospheric conditions and differences in illumination can also complicate comparisons between dates.

And NDVI is not a universal forest-health score. It can respond to canopy density, seasonal development, water stress and other factors. A change in NDVI is a useful signal to investigate, not a diagnosis by itself.

## Radar sensors: sending a signal and measuring its return

Synthetic aperture radar works differently. Instead of waiting for sunlight to illuminate the surface, a radar satellite transmits microwave pulses and measures the energy scattered back towards the sensor.

This is why Sentinel-1 can collect imagery during both day and night, and through cloud cover. Its C-band radar signal is not blocked by clouds in the same way as optical wavelengths.

The returning signal, often described through backscatter, depends on several properties of the observed surface:

- Surface roughness and geometry.
- Vegetation structure and the arrangement of branches and leaves.
- Water content in vegetation and soil.
- Radar wavelength, viewing angle and polarisation.
- The relationship between the radar signal and the orientation of objects on the ground.

This makes radar valuable for monitoring forest structure and changes that may be difficult to observe in optical imagery alone.

But radar is not a magic solution for cloudy days. Soil moisture, rainfall, vegetation water content and acquisition geometry can all influence the signal. A difference between two radar images does not automatically mean that a forest has changed.

## Why combining both can be more useful

Optical and radar data provide complementary information.

Imagine monitoring a forest area in Belgium through a cloudy winter. Optical observations may be limited by persistent cloud cover. Radar acquisitions can still provide information about changes in the scattering properties of the surface.

Later, when suitable optical imagery becomes available, vegetation indices and spectral information can help interpret what happened.

This is not simply a matter of stacking two images together. The datasets have different spatial resolutions, acquisition geometries, temporal coverage and physical meanings. They need appropriate preprocessing, alignment and interpretation before they can be combined.

Research has demonstrated the value of combining Landsat, Sentinel-2 and Sentinel-1 observations for near-real-time forest disturbance monitoring. The different sensors help provide a more complete picture than any one dataset could offer alone <span class="citation">(Tang et al., 2023)</span>.

## What should we choose?

There is no universally better sensor. The choice depends on the question.

| Research question                                                         | Potentially useful data                                  |
| ------------------------------------------------------------------------- | -------------------------------------------------------- |
| How does vegetation greenness change during the growing season?           | Optical imagery                                          |
| Is there a possible disturbance during cloudy periods?                    | Radar time series                                        |
| Has the forest canopy changed?                                            | Optical and radar observations                           |
| Can we estimate forest biomass?                                           | Radar, optical data and additional reference information |
| Is a detected change caused by logging, fire, drought or another process? | Multi-sensor observations and independent validation     |

The final point is particularly important. Remote sensing can identify patterns and possible disturbances, but attributing their causes is a more demanding task. Automated approaches can help, although they still need appropriate reference data and careful validation <span class="citation">(Stahl et al., 2023)</span>.

## The bigger picture

Satellite observations are not interchangeable photographs of the Earth. They are measurements produced by different physical interactions between electromagnetic radiation and the surface.

Optical sensors tell us about reflected light. Radar sensors tell us about microwave scattering. Each provides a different perspective, and both have limitations.

For environmental monitoring, the most useful question is therefore not which satellite is best. It is which combination of observations can answer the scientific question reliably.

### References

European Space Agency. (n.d.). *Earth observation glossary*. [https://www.esa.int/Applications/Observing_the_Earth](https://www.esa.int/Applications/Observing_the_Earth)

Stahl, A. T., Andrus, R., Hicke, J. A., Hudak, A. T., Bright, B. C., & Meddens, A. J. H. (2023). Automated attribution of forest disturbance types from remote sensing data: A synthesis. *Remote Sensing of Environment, 285*, 113416. [https://doi.org/10.1016/j.rse.2022.113416](https://doi.org/10.1016/j.rse.2022.113416)

Tang, X., Bratley, K. H., Cho, K., Bullock, E. L., Olofsson, P., & Woodcock, C. E. (2023). Near real-time monitoring of tropical forest disturbance by fusion of Landsat, Sentinel-2, and Sentinel-1 data. *Remote Sensing of Environment, 293*, 113626. [https://doi.org/10.1016/j.rse.2023.113626](https://doi.org/10.1016/j.rse.2023.113626)
