# ndvi-change-analysis
Vegetation change analysis using Sentinel-2 and Python
# NDVI Change Analysis

## The Goalbn
Measure vegetation change in Hartebeespoort between 2019 and 2025.

## Data
- Images used: S2A_35JNM_20190502_1_L2A (2 May 2019) and S2B_35JNM_20250514_1_L2A (2025)
- Cloud cover: less than 0.01% for both images
- Processing baseline: 05.00 for both images
- Offset correction: not needed, because the data provider had already
  applied it to both images

## Method
1. Calculated NDVI for both dates
2. Subtracted the two to find change
3. Produced a change map

## Results

### Vegetation change map (2025 minus 2019)
![NDVI change map](vegetatioin map.png)

The biggest change in my study area is on the water, not on the land. In the
northern part of Hartbeespoort Dam, the surface was covered in green in 2019,
and by 2025 it was gone.

### NDVI in each year
![NDVI 2019 and 2025](ndvi_comparison.png)

In 2019, the northern basin had very high NDVI, which is unusual for open water.
In 2025, the same area had NDVI close to that of the rest of the dam.

### True colour images
![True colour, enhanced](true_colour_comparison_stratched_contrast.png)

In the 2019 image, the northern basin has a green tint. In 2025, it looks
like the rest of the water.

### Interpretation
All three views point the same way: the green layer on the water in 2019 was no
longer there in 2025. This fits with floating plants or algae, which Hartbeespoort
Dam is known to have had. I cannot confirm the exact cause from satellite images
alone, so I treat this as a likely explanation and not a proven fact.

The round patterns on the farmland in the south-west are crop circles. Their
colours depend on what stage the crops were at on the day of each image, so they
do not show permanent land cover change.

### Limitations
- Only one image was used for each year, so the results show two moments in
  time and not a long-term trend.
- The two images were taken on different dates, so water and crop conditions differ.


## Tools
Python, Rasterio, NumPy, Matplotlib, Google Colab

## Author
Mpho Motlou, Geomatics graduate
