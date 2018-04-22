# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.

### How can I add a question?
Go into editing mode using the edit button at the top-right. Then scroll the end of the document and add a new line, starting with h3, or three hash-tags.  Type a short title to your question.  Then start a new line and add more information.

### I can't calculate new geometries based on my custom projection
First, make sure your new projection is really in the `spatial_ref_sys` table, and that all the parameters are correct.
Second, make sure your geometry column is registered in the `geometry_columns` table, and that it's registered to the new SRID you're trying to project to.
Third, make sure the geometry you're translating from really exists, and has data.  Check this with the `astext()` function and check it's registration in the `geometry_columns` table.
Finally, make sure the geometry you're translating from has all the same SRID's as the column it is registered to.  Check this with the `srid()` function (similar to 'astext()', but it tells you the SRID for each record in the geometry column).

### I can't map a field from a database with Graduated Symbols in QGIS
This is probably caused by the field being recognized as a data type other than a number.  Double check the fields in the layer's properties to make sure it's the right data type.  Then double check the column's data type in the database.  Remember to specify the data type when you create a new column in the database by adding `REAL` or `INTEGER` to the `ALTER TABLE ... ADD COLUMN ...` statement.

If you have calculated a numeric field on the fly in a `SELECT` query and added the results to the QGIS map canvas, the data type might be registered as `TEXT`, making it impossible to use for mapping numerical data.  In this case, you're better off adding a new column in DB Manager with the correct data type and using `UPDATE` to make a permanent record of the calculation.  See Pre Lab 3, where we calculated DistJoin based on information selected from another table.

### Why won't my new column in the database show up in QGIS?
If you first add a table to QGIS from DB Manager and then you change the schema of that table in DB Manager by adding a table, the new column does not show up in the QGIS attribute table.  It doesn't seem to matter if you re-connect the database or add new versions of the layer, or even disconnect the database, close QGIS, start a new QGIS project, and re-connect the database.  This problem even persisted through making a new copy of the database!  This observation led me to believe there must be some metadata about the table stored in the database itself... and there is, in the `geometry_columns_field_infos` and `geometry_columns_statistics` metadata tables.  
You can update these with a SpatiaLite function: `SELECT UpdateLayerStatistics('table-name')`.  For example, if I need to update columns/fields for a table named `Districts`, you can use `SELECT UpdateLayerStatistics('Districts')` to update all the metadata for that table.  The next time you add `Districts` to the map, it will have all of its columns.
If you're wondering why SpatiaLite wasn't programmed to update these statistics automatically, read the programmers' discussion about this issue [here](https://groups.google.com/forum/#!topic/spatialite-users/FOq1DPRDkJw).
Believe it or not, similar issues crop up in ArcGIS as well-- sometimes you have to use a `calculate statistics` tool to update the statistics for a raster dataset before the dataset can be displayed or used in analysis.

### Why won't my shapefile layer import from QGIS to SpatiaLite using DB Manager?
SpatiaLite creates a primary key column for each table it imports, and tries to name it `pk` by default. However, if your shapefile was previously exported from SpatiaLite, then it already has a `pk` column, and the conflict causes DB Manager to crash. There are two solutions to this:
1) delete the `pk` column from the shapefile before you import it.
*-or-*
2) while using the import layer tool in DB Manager, specify the primary key to use `cat` as a primary key, since it is of type `integer` and all the values are unique.

### Why doesn't my custom projection work?
This question could come from observing that the custom projection will not display in QGIS or from observing that a new column with the custom projection is not properly storing transformed coordinates.  The most common solutions I've seen are:  
1) Make sure you haven't accidentally switched latitude and longitude.  
2) Make sure you have included one and only one datum, either in the form of `+datum`, or a combination of `+ellps` and `+towgs84`.  Also note that these seem to be case-sensitive, i.e. `wgs84` is not the same as `WGS84`.

## Questions about Lab Eight

1. If you're really stuck on this lab, please take some time away from the computer to do the readings.
2. The general idea is to find & choose the best way to deal with the SLC-off gaps before running any kind of classification tool. Between patching any combination of granules, closing gaps, or closing gaps with spline, choose the best option.
3. It looks like "clustering for grids" is now named "k-means clustering for grids".
4. Saving grids in SAGA: the easiest way is to set any of the output grid settings when you run a module. Outputs usually have "<<" before the output grid option. (and likewise, ">>" for any input grids). You can also save the data for grid files by right-clicking the relevant grid in the Data panel of SAGA. You will also be prompted to save any unsaved grids when you close the SAGA gui, where you can simply check any of the unsaved grids to get them saved upon closing (this is a riskier option, in case SAGA were to crash during the middle of your work).
5. Trouble with optical calibration (see below, and also, you may try running Image Concatenation and Optical Calibration in the Orfeo program rather than through QGIS. You'll have slightly more control over the modules by going through Orfeo directly).

### Optical calibration in Orfeo returning a raster of 0's
Some thoughts from Joe:
1. are you sure the output is all 0's or is it just displaying poorly? Use identify tool to inspect some particular values.
2. did you force the output to be of the integer type?  It will need to be double or float to store decimals.
3. try doing this with only the blue, green, red, NIR, and two SWIR bands

When I run the optical calibration tool on my concatenated image, the output raster values are all 0. I'm fairly confident I grabbed the correct numbers from the metadata files for each scene, and my .txt files are formatted as in the tutorial, just for all 6 bands. I checked the "logs" tab in the tool and there are no error messages and the tool seems to be accessing all of the information and attached files correctly. Has anyone else had this issue or are there any other things to troubleshoot for? 

When I try to Optically Calibrate I get a message that says
"'Optical Calibration' has failed with return status -1. Please refer to 'OpticalCalibration' documentation and check log tab.'" Not sure how this differs from getting return values of zero, but I have written and rewritten all of the inputs and everything seems like it should work. My gains and bias document and my solar illuminations document are both notepad--did anyone try using other applications? I used the parameters from the metadata but still had no output. (Matia)
Use notepad++, I found that using notepad gave weird breaks in the texts. - Steven

Can anyone who is stuck on optical calibration resulting in 0's copy their attempted run of the algorithm (find in Processing -> History in the QGIS document you were using)? There just isn't enough context here or from a few email queries for me to figure out what the issue is. For context, my optical calibration test on the first four bands looks like this:

`processing.runalg("otb:opticalcalibration","C:/Users/josephh/Documents/openGIS/KiliLULC/LE07_L1TP_168062_20120105_20161204_01_T1/nodata/ConcatenateImages_1234.tif",128,0,37,7,5,1,2012,54.74805,126.648,90,0,"C:/Users/josephh/Documents/openGIS/KiliLULC/LE07_L1TP_168062_20120105_20161204_01_T1/gainsBiases.True","C:/Users/josephh/Documents/openGIS/KiliLULC/LE07_L1TP_168062_20120105_20161204_01_T1/solarIllumination.txt","",2,1,"C:/Users/josephh/Documents/openGIS/KiliLULC/LE07_L1TP_168062_20120105_20161204_01_T1/calibrate1234inQGIS.tif")`

Also, please confirm that the bands all look OK after concatenating them.