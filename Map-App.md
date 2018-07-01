# Map App

## Supported Map Formats
###  GeoTIFF
This is an extension to the TIF format to include coordinates and projections in an image of a map. A GeoTIFF file always includes an image of a map and enough information to calculate the location of a point in the real world on the image and vice-versa. Since the format is from the early 90s, it does not support modern projections like EPSG-3857.

Advantages:
* Supports the Lambert projection that is commonly used for US maps.

Disadvantages:
* needs a lot of RAM. Showing an US sectional map that is 85 MB in size requires about 1 GB of RAM.