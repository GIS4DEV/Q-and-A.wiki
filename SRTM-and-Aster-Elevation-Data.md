# What's going on with SRTM and Aster global elevation models?

SRTM digital elevation model V003: [https://lpdaac.usgs.gov/dataset_discovery/measures/measures_products_table/srtmgl1n_v003](https://lpdaac.usgs.gov/dataset_discovery/measures/measures_products_table/srtmgl1n_v003) 

Aster Global digital elevation model v002: [https://lpdaac.usgs.gov/dataset_discovery/aster/aster_products_table/astgtm_v002](https://lpdaac.usgs.gov/dataset_discovery/aster/aster_products_table/astgtm_v002) 

To conceptualize the lab exercise last Monday (February, 26), it might be a good idea to check out ArcGIS' hydrology toolset
http://desktop.arcgis.com/en/arcmap/10.3/tools/spatial-analyst-toolbox/an-overview-of-the-hydrology-tools.htm (Maria)
 
In my group we struggled a bit to conceptualize the elevation models in relation to possible errors. When we analyzed the aster elevation data we noticed some channels had higher elevations as they went downhill, which confused us because it should be just the opposite. Our error raster for the SRTM data then perfectly matched up with what we saw as possible errors in the aster elevation model. The error raster for the aster elevation model had high levels of possible error in a similar area but it did not match as well as the SRTM data. We did not get to spend much time comparing the channels between the two data sets because we were so stuck on how the errors did not match up as we would have expected. We did not come to any conclusions as to why the errors played out that way but perhaps it has something to do with how the data is collected differently between the two data types. Unfortunately, we did not have enough time to investigate possible explanations. -Hannah K.