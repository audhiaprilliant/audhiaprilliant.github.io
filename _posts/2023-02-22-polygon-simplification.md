---
layout: post
title:  "Fewer Points, Same Field: Simplifying Polygons for Faster Maps"
subtitle: "I tried to make farm field boundaries lighter, made them three times heavier first, and then found the right tool"
author: audhi
categories: [ article ]
tags: [ gis, python, data engineering ]
math: true
---
One easy way to map a rice field is to walk around it with a phone. A GPS app records your position every second or two, and when you are back at the start, you have a polygon: the shape of the field.

It is simple and cheap. But it has a side effect. In the data I worked with, the app saved a point about every **1.3 meters**. A normal field of 0.6 hectares then needs around **260 points**. That is fine for one field. On a map dashboard that shows thousands of fields, the browser has to download and draw millions of points, and the map becomes slow.

So my goal was simple: **keep the shape, use fewer points.** This post is about how I first did the opposite, and what finally worked.

### The data

I tested with 10 rice fields from one area. On average a field was 6,144 m² (about 0.61 ha), and the boundary was about 352 m long. Together the 10 fields had **2,618 points**.

The real file also contains details about the farmers, so I don't show the real fields here. The pictures in this post use a made-up field drawn in the same way (a point every 1.3 m). All the numbers in the tables come from the 10 real fields.

### Try 1: keep one point out of four

My first idea was to take the outline and place new points at equal steps along it, but only a quarter as many. I used `splprep` and `splev` from SciPy for this. With the setting `k=1`, the "spline" is just straight lines between the original points, so it works like walking along the boundary and dropping a pin at regular steps.

```python
from scipy.interpolate import splprep, splev
import numpy as np

tck, u = splprep([lon, lat], s=0, k=1, per=True)       # the outline as one path
lon_new, lat_new = splev(np.linspace(0, 1, len(lat) // 4), tck)
```

One small problem came first. `splprep` stopped with an "invalid inputs" error. The reason: the GPS sometimes saved the same position twice in a row, and the function can't handle two identical points next to each other. Removing those duplicates fixed it.

The result for one field: **273 points became 68**. For all 10 fields, 2,618 became 650. A good start.

### Try 2: make it smooth

The new outlines looked a bit sharp and jagged at the corners. So I added a second step to round them: **Chaikin's corner cutting** (Chaikin, 1974).

The idea is very simple. For every line between two points $$P_1$$ and $$P_2$$, you make two new points, one at 1/4 of the way and one at 3/4 of the way:

$$
Q = \tfrac{3}{4} P_1 + \tfrac{1}{4} P_2 \qquad R = \tfrac{1}{4} P_1 + \tfrac{3}{4} P_2
$$

Then you throw away the old corner points. For example, with $$P_1 = (0, 0)$$ and $$P_2 = (4, 4)$$:

$$
Q = \tfrac{3}{4}(0, 0) + \tfrac{1}{4}(4, 4) = (1, 1) \qquad R = \tfrac{1}{4}(0, 0) + \tfrac{3}{4}(4, 4) = (3, 3)
$$

Do this a few times and every sharp corner becomes a soft curve.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/polygon-algorithms.png" alt="Left: Chaikin corner cutting on a triangle shape with corners P1 (0,0), P2 (4,4) and P3 (8,0). New points Q (1,1) and R (3,3) are placed at one quarter and three quarters of each line, and the orange line through the new points cuts off the sharp corner at P2. Right: Douglas-Peucker. A dashed line goes from A (0,0) to B (8,6). Point C (5,2) is 1.4 m away from the line, shown with a dotted perpendicular line, so it is kept." />
  <figcaption>Figure 1: Left: Chaikin's method replaces each corner with two new points. Right: Douglas-Peucker measures how far a point is from a straight line (more about this below).</figcaption>
</figure>

It worked. The fields looked smooth and natural. Then I checked the number of points.

Each round of Chaikin turns every line into two new points. In my code, a closed outline with $$n$$ points becomes $$2(n-1) + 1$$ points. For a field with 60 points and 3 rounds:

$$
60 \rightarrow 2(59) + 1 = 119 \rightarrow 2(118) + 1 = 237 \rightarrow 2(236) + 1 = 473
$$

So 60 points became 473. Over the 10 fields, the "simplified" file ended with **more than 5,100 points, about twice the original 2,618**. The saved file was 788 KB, compared with 235 KB for the original. I had made the data more than three times bigger.

The lesson was clear, and a little embarrassing: **smoothing is not simplifying.** Smoothing makes a shape look nicer, usually by *adding* points. Simplifying removes points you don't need.

### The right tool: Douglas-Peucker

There is a classic algorithm made for exactly this job: **Douglas-Peucker** (Douglas & Peucker, 1973). It is from 1973 and it is still everywhere in map software.

It works like this:

1. Draw a straight line from the first point to the last point.
2. Find the point that is **farthest** from this line.
3. If that distance is smaller than a tolerance you choose (say 1 meter), all the points in between can go. The straight line is good enough.
4. If it is bigger, keep that point, split the line there, and repeat steps 1 to 3 on both halves.

The only math is the distance from a point to a line. For a line from $$A = (x_1, y_1)$$ to $$B = (x_2, y_2)$$ and a point $$C = (x_0, y_0)$$:

$$
d = \frac{\lvert (y_2 - y_1)\,x_0 - (x_2 - x_1)\,y_0 + x_2 y_1 - y_2 x_1 \rvert}{\sqrt{(y_2 - y_1)^2 + (x_2 - x_1)^2}}
$$

With the numbers from Figure 1, $$A = (0, 0)$$, $$B = (8, 6)$$ and $$C = (5, 2)$$, in meters:

$$
d = \frac{\lvert 6 \times 5 - 8 \times 2 + 0 - 0 \rvert}{\sqrt{6^2 + 8^2}} = \frac{\lvert 30 - 16 \rvert}{\sqrt{100}} = \frac{14}{10} = 1.4 \text{ m}
$$

1.4 m is more than our 1 m tolerance, so point C is kept. A point only 0.6 m from the line would be removed.

Most of my GPS points sit on almost straight lines along the edges of the field, so they disappear. The corners stay. Figure 2 shows the three versions side by side.

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/polygon-three-versions.png" alt="Three outlines of the same made-up field. Left: the original GPS outline with 234 points, slightly wobbly. Middle: after spline and Chaikin smoothing, a smooth outline with rounded corners and 457 points. Right: after Douglas-Peucker with a 1 meter tolerance, a clean outline with only 9 points that keeps the corners." />
  <figcaption>Figure 2: The same made-up field in three versions. Smoothing (middle) doubled the points. Douglas-Peucker with a 1 m tolerance (right) kept the shape with 9 points.</figcaption>
</figure>

### The numbers on the real fields

I ran every method on the 10 real fields. To compare fairly, I measured the file size with only the coordinates and no extra spaces. "Largest shift" is how far the new outline moves away from the original at its worst point. "Area change" is the average change in field area.

| Method | Points | File size | Area change | Largest shift |
|---|---|---|---|---|
| Original | 2,618 | 71.0 KB | - | - |
| Try 1: one point in four | 650 | 26.5 KB | −0.20% | 2.10 m |
| Try 2: one in four + Chaikin | 5,130 | 205.3 KB | −0.29% | 2.21 m |
| Douglas-Peucker, 0.5 m | 287 | 10.6 KB | +0.05% | 0.69 m |
| Douglas-Peucker, 1 m | 162 | 6.4 KB | +0.02% | 0.98 m |
| Douglas-Peucker, 2 m | 109 | 4.6 KB | −0.86% | 1.94 m |

<figure class="editorial">
  <img src="{{ site.baseurl }}/assets/images/polygon-file-size.png" alt="Horizontal bar chart of file size for 10 fields: original 71.0 KB with 2,618 points, spline resample 26.5 KB with 650 points, spline plus Chaikin 205.3 KB with 5,130 points, Douglas-Peucker 1 m 6.4 KB with 162 points." />
  <figcaption>Figure 3: File size for the 10 real fields (coordinates only). Smoothing made the file almost three times bigger. Douglas-Peucker made it about eleven times smaller.</figcaption>
</figure>

With a 1 m tolerance, Douglas-Peucker removed **94% of the points**, and the area changed by only 0.02%. It was also *more* accurate than my first try. The first try moved the outline by up to 2.1 m and still kept four times more points.

The smoothing step also made every field a bit smaller. Rounding a corner cuts a little piece off. My notes show an average loss of 0.0017 ha, which is 17 m² per field. That's small, but if the field area is used to calculate fertilizer or a loan, people will notice.

### Is a 1 meter error OK on a map?

It depends on the zoom level. First, where does the size of a pixel come from?

A normal web map (like OpenStreetMap or Google Maps) treats the Earth as a ball with a radius of 6,378,137 m. So the distance around the equator is:

$$
2\pi \times 6{,}378{,}137 \approx 40{,}075{,}017 \text{ m}
$$

At zoom 0, the whole world fits in one square tile that is 256 pixels wide. So one pixel covers:

$$
\frac{40{,}075{,}017 \text{ m}}{256 \text{ px}} \approx 156{,}543 \text{ m per pixel}
$$

That is 156 km in one pixel. Each zoom level makes the map twice as wide, so we divide by 2 again for every level. The map also gets stretched as you move away from the equator, so we multiply by the cosine of the latitude. Together:

$$
\text{meters per pixel} = \frac{156{,}543 \times \cos(\text{latitude})}{2^{\text{zoom}}}
$$

At zoom 16, a common level for looking at a village, and a latitude of about 7° south (Java):

$$
\frac{156{,}543 \times \cos(7^\circ)}{2^{16}} = \frac{156{,}543 \times 0.99}{65{,}536} \approx 2.4 \text{ m}
$$

So one pixel is about 2.4 m wide. A shift of less than 1 m is smaller than half a pixel, and nobody can see it. For a dashboard that shows many fields, 1 m is a safe choice. If you need exact areas for a report, keep the original data for that and use the simple version only for drawing.

### A bonus: too many decimals

While looking at the file, I noticed the coordinates had 8 decimals, like `109.12345678`. One degree of latitude is about 111 km, so:

$$
8 \text{ decimals: } 111{,}320 \text{ m} \times 0.00000001 \approx 1.1 \text{ mm}
$$

$$
6 \text{ decimals: } 111{,}320 \text{ m} \times 0.000001 \approx 11 \text{ cm}
$$

A phone GPS is usually accurate to a few meters, so millimeters are fake precision. Rounding to 6 decimals made the Douglas-Peucker file even smaller: from 6.4 KB to 4.6 KB.

### The code

In the end, the whole solution is a few lines with GeoPandas:

```python
import geopandas as gpd

gdf = gpd.read_file("fields.geojson")
gdf_m = gdf.to_crs(epsg=32749)                 # a UTM zone, so the units are meters
gdf_m["geometry"] = gdf_m.simplify(1.0, preserve_topology=True)   # Douglas-Peucker, 1 m
gdf_small = gdf_m.to_crs(epsg=4326)            # back to longitude and latitude
gdf_small.to_file("fields_small.geojson", driver="GeoJSON", COORDINATE_PRECISION=6)
```

Two details matter here:

- **Change to a projection in meters first.** If you run `simplify(1.0)` on longitude and latitude, the tolerance is 1 *degree*, which is about 111 km, and your fields disappear. Pick the UTM zone for your area (EPSG:32749 is zone 49S).
- **`preserve_topology=True`** stops the outline from crossing itself or collapsing into a line.

On the 10 fields, this snippet took the file from 76 KB to 5.5 KB.

### What I learned

1. **Smoothing and simplifying are different jobs.** One makes a shape prettier, the other makes it lighter. I needed the second.
2. **Count the points after every step.** I only found my mistake because I printed the numbers.
3. **Use the classic algorithm first.** Douglas-Peucker is old, simple, and built into Shapely, GeoPandas, QGIS and PostGIS. There is also Visvalingam-Whyatt (1993), which removes the points that make the smallest triangles, and the free tool mapshaper if you prefer clicking to coding.
4. **Choose the tolerance with the map in mind.** Compare it with the size of a pixel at the zoom level people will use.
5. **Keep the original for measurements.** Simplified shapes are for drawing. Areas and official numbers should come from the full data.

### Final thoughts

My first two tries were not wasted. Chaikin's method is great when you want a nice-looking curve, and resampling is useful in other places. They just weren't the answer to my question. The question was "how do I send less data to the map?", and the answer was a 50-year-old algorithm and one line of code.

**References**

- Douglas, D. H., & Peucker, T. K. (1973). [Algorithms for the reduction of the number of points required to represent a digitized line or its caricature](https://doi.org/10.3138/FM57-6770-U75U-7727). *Cartographica*, 10(2), 112-122.
- Chaikin, G. M. (1974). [An algorithm for high-speed curve generation](https://doi.org/10.1016/0146-664X(74)90028-8). *Computer Graphics and Image Processing*, 3(4), 346-349.
- Visvalingam, M., & Whyatt, J. D. (1993). [Line generalisation by repeated elimination of points](https://doi.org/10.1179/000870493786962263). *The Cartographic Journal*, 30(1), 46-51.
- Shapely, [simplify](https://shapely.readthedocs.io/en/stable/reference/shapely.simplify.html).
- OpenStreetMap Wiki, [Zoom levels](https://wiki.openstreetmap.org/wiki/Zoom_levels) (meters per pixel at each zoom level).
- [mapshaper](https://mapshaper.org/), a free online tool for simplifying shapes.
