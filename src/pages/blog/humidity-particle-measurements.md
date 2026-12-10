---
layout: ../../layouts/BlogPost.astro
title: "Why humidity matters when measuring particles"
publishAt: "2027-01-07T00:00:00+01:00"
category: "SENSOR MEASUREMENTS"
description: "An optical particle sensor can report a higher particle concentration on a humid day, even when the amount of dry particulate material in the air has not increased by the same amount."
readTime: "4 MIN READ"
---
# Why humidity matters when measuring particles

*An optical particle sensor can report a higher particle concentration on a humid day, even when the amount of dry particulate material in the air has not increased by the same amount.*

This is one of the reasons why interpreting aerosol measurements is not always straightforward.

Relative humidity is often recorded as an additional environmental parameter. But for aerosol measurements, it can be much more than background information.

It can influence the particles themselves — and the instruments used to measure them.

## Particles can absorb water

Some aerosol particles are hygroscopic, meaning that they take up water from the surrounding air.

As relative humidity increases, these particles can grow in size. The amount of water they absorb depends on their chemical composition and the surrounding conditions.

For example, many inorganic salts are strongly hygroscopic, while other particle components may absorb much less water.

The relationship between particle composition, water uptake and cloud condensation activity has been described using the hygroscopicity parameter κ <span class="citation">(Petters & Kreidenweis, 2007)</span>.

In simple terms: two particles with the same dry diameter can have different wet diameters when exposed to the same relative humidity.

## Why optical sensors are affected

Many low-cost particulate matter sensors use light scattering to estimate particle concentrations.

The basic idea is that particles passing through a light beam scatter light, and the instrument uses the detected signal to estimate particle properties.

However, if a particle absorbs water and becomes larger, its scattering behaviour can change.

The sensor may interpret this increase in scattered light as an increase in particle size or mass concentration.

This means that a higher sensor reading does not necessarily indicate that more dry particulate material has entered the air.

In an experimental evaluation of five light-scattering PM sensors, <span class="citation">Wang et al. (2021)</span> found that relative humidity affected sensor readings differently depending on the hygroscopic properties and composition of the particles. The magnitude of the effect also varied between sensor models.

That last point is important: there is no single humidity correction that automatically works for every optical sensor.

## What happens at very high humidity?

At high relative humidity, some particles can take up substantial amounts of water.

Under conditions close to saturation, fog or mist droplets may also be present. Depending on the instrument design, these droplets can contribute to optical signals and affect the reported particle concentration.

Humidity can therefore influence measurements through several different pathways:

- Hygroscopic growth of particles.
- Changes in particle optical properties.
- Formation of fog or mist droplets.
- Moisture-related effects on the sensor itself.

These effects should not be treated as identical. A sensor responding to larger hygroscopic particles is not necessarily experiencing the same problem as a sensor exposed to condensation inside its electronics.

## Should we correct the measurements?

Sometimes, but correction requires care.

A simple correction based only on relative humidity may not be sufficient because particle composition, size distribution and sensor design also matter.

<span class="citation">Wang et al. (2021)</span> demonstrated that the response of cost-effective sensors depended on the hygroscopic properties of the tested aerosol materials. They recommended calibration using particles representative of the environment where the sensors would be used.

A useful measurement campaign should therefore consider:

1. Recording relative humidity and temperature alongside particle measurements.
2. Comparing optical sensor readings with an appropriate reference instrument.
3. Understanding the aerosol composition and size distribution, where possible.
4. Evaluating sensor performance across the humidity range expected during the campaign.
5. Documenting whether measurements are reported at ambient conditions or corrected to a specified reference condition.

The last point is particularly important when comparing datasets from different instruments or locations.

## Humidity is not just a nuisance parameter

It is easy to treat humidity as something that complicates measurements and should simply be removed from the data.

But water uptake is also a real atmospheric aerosol process. It changes particle size, optical properties and interactions with the surrounding atmosphere.

In atmospheric research, hygroscopic growth is relevant to visibility, cloud condensation nuclei and aerosol–cloud interactions. In indoor measurements, it can influence the interpretation of optical particle sensor readings.

The challenge is to distinguish between changes in the aerosol itself and changes in how an instrument responds to that aerosol.

So, next time a particle concentration increases on a rainy or humid day, it may be worth checking the relative humidity before celebrating — or panicking — about the new measurement peak.

## References

Petters, M. D., & Kreidenweis, S. M. (2007). A single parameter representation of hygroscopic growth and cloud condensation nucleus activity. *Atmospheric Chemistry and Physics, 7*(8), 1961–1971. [https://doi.org/10.5194/acp-7-1961-2007](https://doi.org/10.5194/acp-7-1961-2007)

Wang, P., Xu, F., Gui, H., Wang, H., & Chen, D.-R. (2021). Effect of relative humidity on the performance of five cost-effective PM sensors. *Aerosol Science and Technology, 55*(8), 957–974. [https://doi.org/10.1080/02786826.2021.1910136](https://doi.org/10.1080/02786826.2021.1910136)
