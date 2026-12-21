---
layout: post
title:  "Watching Rice Fields from Space with NDVI"
subtitle: "Satellite data, QGIS and Python, and why clouds make it hard"
author: audhi
categories: [ article ]
tags: [ remote sensing, python, gis ]
math: true
---
Stand at the edge of a rice field and you can see maybe one hectare. The rest is hidden behind trees, houses and the next field. A satellite sees thousands of fields in one picture, every few days, for free. The big question is simple: can a picture from space tell us how the crops are doing?

I tried to answer that question in a rice-field project in Central Java. We compared satellite images with photos taken in the fields between December 2022 and January 2023. Some fields were still flooded and muddy. Some had tiny seedlings standing in water. Others were already thick and green. This post is about the tool that connects the two worlds: **NDVI**. I will explain the idea, show some real examples, list the data and tools I use, and talk about the things that go wrong.

### What is NDVI?

NDVI stands for *Normalized Difference Vegetation Index*. It uses only two numbers for each pixel: how much red light and how much near-infrared (NIR) light the ground reflects.

$$
\text{NDVI} = \frac{\text{NIR} - \text{Red}}{\text{NIR} + \text{Red}}
$$

Why do these two colours matter? A healthy leaf has chlorophyll, and chlorophyll **absorbs** red light for photosynthesis. But the inside of the leaf **reflects** near-infrared light strongly, because plants do not need it and it would only heat them up. So a green field is dark in red and very bright in NIR. Bare soil, buildings and water do not have this pattern.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-spectral-curves.png" alt="Reflectance curves of healthy vegetation, bare soil and water across wavelengths, with the red and near-infrared bands marked" />
  <figcaption>Figure 1: Healthy vegetation has a big jump between red and near-infrared. Soil rises slowly, and water stays low. The curves are simplified, only to show the shape.</figcaption>
</figure>

Here are three examples with typical reflectance values (0 to 1):

| Surface | Red | NIR | NDVI |
|---|---|---|---|
| Dense crop | 0.05 | 0.45 | (0.45 − 0.05) / (0.45 + 0.05) = **0.80** |
| Bare soil | 0.25 | 0.30 | (0.30 − 0.25) / (0.30 + 0.25) = **0.09** |
| Water | 0.04 | 0.02 | (0.02 − 0.04) / (0.02 + 0.04) = **−0.33** |

The result always stays between −1 and 1, which makes it easy to compare different places and different dates. As a rule of thumb:

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-value-ranges.png" alt="Typical NDVI ranges: water below 0, bare soil and buildings 0 to 0.2, sparse vegetation 0.2 to 0.5, dense vegetation 0.6 to 0.9" />
  <figcaption>Figure 2: Typical NDVI values. The limits are not exact and change with the crop, the season and the sensor.</figcaption>
</figure>

NDVI is old. A team led by John Rouse described it in the early 1970s, using data from the first Landsat satellite (called ERTS-1 at that time, launched in 1972). More than fifty years later, it is still the first index many people calculate, because it is simple and it works.

### What do people use it for?

- **Crop monitoring.** You can follow how a crop grows over a season, spot fields that grow slower than their neighbours, and estimate the growth stage.
- **Drought early warning.** If NDVI this month is much lower than the average of past years for the same month, something is wrong. Food security programmes such as FEWS NET use this kind of "NDVI anomaly" to warn about bad harvests.
- **Yield and area estimates.** Crop monitoring programmes combine NDVI with weather and field data to forecast production over large regions.
- **Land cover change.** Forest loss, new plantations, a new housing area on top of old rice fields: all of them leave a trace in NDVI.
- **Plantation and forest health.** Plantation companies use NDVI maps to find blocks with sick trees.
- **Cities.** NDVI shows how much green space a city has, and where it has none.
- **Insurance.** Some crop insurance products use satellite data to check whether a field really had a problem.

### A case: rice fields in Central Java

The pictures below come from my own work. On the left is a true-colour image, like a normal photo from space. The red box is the area we studied. On the right is a classified map of the same scene, where each colour is a class: bright green is vegetation, orange is bare or dry land, blue is water, purple is built-up area, and white is cloud.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-scene-classified.jpg" alt="True-colour satellite image with a red box around the study area, next to a classified map of the same scene" />
  <figcaption>Figure 3: The same scene as a true-colour image (left) and as a classified map (right). The river, the village and the clouds are easy to find in both.</figcaption>
</figure>

Now the NDVI itself. This is another scene, again as a true-colour image (left) and as an NDVI map (right). Warm colours (orange) mean low NDVI, and cool colours (green and blue) mean high NDVI.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-scene-ndvi-map.jpg" alt="True-colour satellite image next to an NDVI map of the same area, where the river and harvested fields are orange and dense vegetation is blue-green" />
  <figcaption>Figure 4: True colour (left) and NDVI (right). The river is orange, because water reflects almost no NIR. The yellow-brown plots on the left side, which look dry in the true-colour image, are also orange.</figcaption>
</figure>

Look at how much more the NDVI map tells you. In the true-colour image, many fields look like the same dark brown. In the NDVI map, you can see the shape of each plot, the small roads between them, and the difference between a field that is still green and one that is already harvested.

To check what the satellite shows, we need to look at the ground. These photos were taken in different fields during December 2022 and January 2023, which is the rainy season. They show how different the fields can be at about the same time.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-field-photos.jpg" alt="Four photos of rice fields: a muddy flooded field, young seedlings in water, and two fields with green rice plants" />
  <figcaption>Figure 5: From a muddy, flooded field to thick green rice, in different fields. A satellite pixel can fall on any of these.</figcaption>
</figure>

In one photo, you can see a **leaf colour chart**: a simple card with green panels. You hold it next to a leaf and find the panel with the closest colour. A darker green leaf usually means that the plant has enough nitrogen. It costs almost nothing, and it gives a number that you can compare with the satellite.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-leaf-color-chart.jpg" alt="A hand holding a leaf colour chart with green panels next to a rice leaf" style="max-width: 560px" />
  <figcaption>Figure 6: A leaf colour chart in the field. Cheap, simple and useful as ground truth.</figcaption>
</figure>

Rice has a special NDVI story, because the field is first a pond. Before and just after transplanting, water covers the soil, and NDVI is close to zero or even negative. Then the plants grow, and NDVI rises to a peak around heading. After that, the leaves turn yellow and NDVI falls until harvest.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-rice-season.png" alt="Illustrative NDVI curve over a rice season: low during land preparation, rising during tillering, peaking at heading, falling during ripening and harvest" />
  <figcaption>Figure 7: A typical shape of NDVI over one rice season. This is an illustration, not measured data. The real timing depends on the variety and the planting date.</figcaption>
</figure>

This is why one image is never enough. A low NDVI in one picture can mean a field that is just planted, a field that is just harvested, or a problem. Only a series of images over time can tell which one it is.

### Where does the data come from?

All of these sources are free, except the last one.

| Source | Pixel size | How often | Good for | Where to get it |
|---|---|---|---|---|
| **Sentinel-2** | 10 m (red and NIR) | About every 5 days | Fields and plots | [Copernicus Data Space](https://dataspace.copernicus.eu) |
| **Landsat 8 and 9** | 30 m | About every 8 days together | Long history, regions | [USGS EarthExplorer](https://earthexplorer.usgs.gov) |
| **MODIS and VIIRS** | 250 to 500 m | Daily | Whole countries, drought | [NASA Earthdata](https://www.earthdata.nasa.gov) |
| **Sentinel-1 (radar)** | 10 m | Every few days | Seeing through clouds | Copernicus |
| **Planet** | About 3 m | Daily | Very small fields (paid) | planet.com |

For fields, I use Sentinel-2 most of the time. It is free, the pixels are small enough, and a new image comes every few days. There are two product levels, and the difference is important: **Level-1C** is the light measured at the top of the atmosphere, and **Level-2A** is corrected to the surface. For NDVI, use Level-2A. It also includes a *scene classification layer* (SCL) that marks clouds, shadows, water and vegetation for you.

If you do not want to download hundreds of megabytes per scene, cloud platforms such as Google Earth Engine and Microsoft Planetary Computer let you run the calculation online.

The satellite is only half of the data. The other half is on the ground: **GPS photos** with the date and place, **plot boundaries** drawn around each field, and measurements like the leaf colour chart. Without them, you can calculate a pretty map, but you cannot say if it is right.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-field-plots.png" alt="Outlines of four field plots, each drawn with a red and a blue line that almost overlap" />
  <figcaption>Figure 8: Outlines of four field plots. Each one is drawn with two lines (red and blue) that almost overlap.</figcaption>
</figure>

### My tools: QGIS and Python

I use both, for different jobs.

**QGIS** is where I look at things. It is free and open source, and it is the fastest way to find out if something is strange before writing any code. My usual steps:

1. Add the red band (B04) and the NIR band (B08), and the SCL layer, as raster layers.
2. Open the **Raster Calculator** and write the formula: `("B08@1" - "B04@1") / ("B08@1" + "B04@1")`
3. Style the result as *Singleband pseudocolor*, for example with a red-yellow-green colour ramp, and set the range from −0.2 to 0.9.
4. Clip it with the boundary of the study area.
5. Use *Zonal Statistics* with the field polygons to get the mean NDVI of each plot.

**Python** is for everything that I want to repeat, for many dates, or for many fields. A function that does the NDVI calculation and removes clouds with the SCL layer looks like this (I tested it on a small synthetic scene):

```python
import numpy as np
import rasterio
from rasterio.enums import Resampling
from rasterio.mask import mask

BAD_SCL = [0, 1, 3, 8, 9, 10, 11]   # no data, saturated, cloud shadow, clouds, thin cirrus, snow


def read_reflectance(path, offset=1000):
    """Sentinel-2 L2A band -> reflectance (0 to 1). Scenes after Jan 2022 carry a +1000 offset."""
    with rasterio.open(path) as src:
        dn = src.read(1).astype("float32")
        profile = src.profile
    return (dn - offset) / 10000, profile


def ndvi(red, nir):
    with np.errstate(divide="ignore", invalid="ignore"):
        return (nir - red) / (nir + red)


def cloud_free_ndvi(red_path, nir_path, scl_path, out_path):
    red, profile = read_reflectance(red_path)
    nir, _ = read_reflectance(nir_path)

    # The scene classification layer (SCL) is 20 m, so resample it to the 10 m grid
    with rasterio.open(scl_path) as src:
        scl = src.read(1, out_shape=red.shape, resampling=Resampling.nearest)

    values = ndvi(red, nir)
    values = np.where(np.isin(scl, BAD_SCL), np.nan, values).astype("float32")

    profile.update(dtype="float32", count=1, nodata=np.nan, compress="deflate")
    with rasterio.open(out_path, "w", **profile) as dst:
        dst.write(values, 1)
    return values


def field_mean(ndvi_path, field_geometry):
    """Mean NDVI inside one field. The geometry must use the same CRS as the raster."""
    with rasterio.open(ndvi_path) as src:
        out, _ = mask(src, [field_geometry], crop=True, nodata=np.nan)
    return float(np.nanmean(out[0]))
```

Quick check with the three surfaces from the table:

```python
>>> ndvi(np.array([0.05, 0.25, 0.04]), np.array([0.45, 0.30, 0.02])).round(2)
array([ 0.8 ,  0.09, -0.33])
```

Run `field_mean` for each field and each date, and you have a time series like the one in Figure 7. QGIS for looking, Python for repeating: it is a good split.

### The challenges

This is the part that people skip in the tutorials. These are the problems that I meet again and again.

**1. Clouds.** This one is the biggest. In Central Java, a big part of the rice is grown in the rainy season, and that is exactly when clouds hide the ground. I counted the white cloud pixels in six scenes that I classified. The small windows had between 2.6% and 13.3% cloud, and 7.5% on average. That does not include cloud shadows, which are dark and look like water or burnt land, so the real loss is higher.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-cloud-share.png" alt="Bar chart of the share of cloud pixels in six scenes, between 2.6 and 13.3 percent" />
  <figcaption>Figure 9: Share of cloud pixels in six scenes. I counted white pixels in the classified maps, so this is only an estimate.</figcaption>
</figure>

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/ndvi-scene-clouds.jpg" alt="A cloudy true-colour scene next to its classified map, where clouds are white" />
  <figcaption>Figure 10: The cloudiest scene (13.3%). Every white patch is a place where we know nothing on this date.</figcaption>
</figure>

What helps: mask clouds and shadows with the SCL layer, combine several images from a 10 to 15 day window, fill gaps by interpolating along time, and use radar (Sentinel-1) when the sky is always cloudy.

**2. Small fields, big pixels.** A 10 m pixel covers 100 square metres. Many plots are small, and the pixels at the edge also contain the bund, a road or a house. That "mixed pixel" gives an NDVI that belongs to nobody. Good plot outlines (like Figure 8) matter, and it helps to shrink the polygon a little, so that only pixels fully inside the field count.

**3. Flooded fields.** As Figure 7 shows, a flooded rice field has a very low NDVI at the beginning. If you only look at one date, you may think that the field is empty or has a problem. Read the whole season, not one image.

**4. The small print of the data.** For example, Sentinel-2 Level-2A scenes processed after January 2022 have an offset: the reflectance is (value − 1000) / 10000 (look for `BOA_ADD_OFFSET` in the metadata file). If you forget the offset, the numbers still look fine, but they are wrong. Take a dense crop with reflectance 0.05 (red) and 0.45 (NIR). The pixel values are 1500 and 5500. The correct NDVI is 0.80. Without the offset, you get (5500 − 1500) / (5500 + 1500) = **0.57**. That is the difference between "very healthy" and "average".

**5. NDVI gets "full".** When the canopy is very dense, NDVI stays around 0.8 to 0.9 and does not change much, even if the plants keep growing. For dense crops, other indices such as EVI, or indices that use the red-edge band, can work better.

**6. Ground truth is expensive.** Every photo, boundary and leaf chart reading means someone visited the field. The visit is also rarely on the same day as the satellite pass, and a week can change a lot in a rice field. This is why I try to keep field data organised from the first day: date, place and what was observed.

**7. Practical things.** One Sentinel-2 tile is 100 km × 100 km, and a single download can be around 1 GB. Different layers can have different coordinate systems and resolutions. For Central Java, I work in UTM zone 49S (EPSG:32749), and I always check that the field polygons use the same one. Most "my map is shifted" problems come from here.

**8. NDVI is not yield.** It measures greenness, not rice. Two varieties, or two planting dates, can have different NDVI and the same harvest. NDVI is a very good *signal*, but a model with weather and field data is needed to turn it into a yield number.

### What I take from this

- **Start simple.** Two bands and one formula already give you a useful map. Look at it in QGIS before you write a pipeline.
- **Think in time series.** For crops, the shape of the curve over a season says more than any single image.
- **Plan for clouds from the beginning.** In the tropics, they are not an exception. They are the normal situation.
- **Keep the ground data.** A few GPS photos and plot boundaries are worth more than another hundred satellite images.

If you want to try, download one Sentinel-2 Level-2A scene of your own area, open it in QGIS, and write the NDVI formula in the Raster Calculator. Then compare the map with what you know about the place. You will learn more in that hour than in a week of reading.

**References**
- Rouse, J. W., Haas, R. H., Schell, J. A., & Deering, D. W. (1974). Monitoring vegetation systems in the Great Plains with ERTS. *Third ERTS Symposium, NASA SP-351*.
- Tucker, C. J. (1979). Red and photographic infrared linear combinations for monitoring vegetation. *Remote Sensing of Environment*, 8(2), 127-150.
- [Copernicus Data Space Ecosystem](https://dataspace.copernicus.eu), [USGS EarthExplorer](https://earthexplorer.usgs.gov) and [NASA Earthdata](https://www.earthdata.nasa.gov) for the data.
- [QGIS](https://qgis.org) and [rasterio](https://rasterio.readthedocs.io) for the tools.
