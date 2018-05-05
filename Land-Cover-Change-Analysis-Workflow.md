## Step 1: Obtain Remote Sensing Data
Detailed instructions are in Lab Five in the course manual. Summary:
* Save a kml file of the area of interest and load it in Earthdata to look for images (spatial filter).
* To find appropriate tiles in Earthdata, apply collection filter (landsat) and temporal filter (years of interest). To further refine the area of interest, apply a spatial filter by grid code derived from a relevant Landsat tile.
* Download granules and geotiff products.
* Uncompress .tar.gz files.
* Note: Remember that most Landsat images will require patching, so download more than one granule.

## Step 2: Write up Metadata for Granules
* Use tips from Lab 4 and end of Lab 5 for metadata format.

## Step 3: Correct the Images

### Landsat 8
These steps are outlined in Lab 7.

### Before Landsat 8
Requires the following: concatenate band images, manage noData, and optical calibration. These steps can be carried out in Orfeo and are outlined in Lab 8. Summary:
* Image concatenation: 
**
* 
