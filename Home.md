# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.
## How can I add a question?
Go to the end of the document and add a new line, starting with h2, or two hash-tags.  Type a short title to your question.  Then start a new line and add more information.
### And how can I add a follow-up question or solution to a question?
Add a new line below the question, and start the line with h3, or three hash-tags, to post a title.  Then start a new line again, and add more information.
### I can't calculate new geometries based on my custom projection
First, make sure your new projection is really in the `spatial_ref_sys` table, and that all the parameters are correct.
Second, make sure your geometry column is registered in the `geometry_columns` table, and that it's registered to the new SRID you're trying to project to.
Third, make sure the geometry you're translating from really exists, and has data.  Check this with the `astext()` function and check it's registration in the `geometry_columns` table.
Finally, make sure the geometry you're translating from has all the same SRID's as the column it is registered to.  Check this with the `srid()` function (similar to 'astext()', but it tells you the SRID for each record in the geometry column).
### I can't map a field from a database with Graduated Symbols in QGIS
This is probably caused by the field being recognized as a data type other than a number.  Double check the fields in the layer's properties to make sure it's the right data type.  Then double check the column's data type in the database.  Remember to specify the data type when you create a new column in the database by adding `REAL` or `INTEGER` to the `ALTER TABLE ... ADD COLUMN ...` statement.

If you have calculated a numeric field on the fly in a `SELECT` query and added the results to the QGIS map canvas, the data type might be registered as `TEXT`, making it impossible to use for mapping numerical data.  In this case, you're better off adding a new column in DB Manager with the correct data type and using `UPDATE` to make a permanent record of the calculation.  See Pre Lab 3, where we calculated DistJoin based on information selected from another table.

###Why won't my new column in the database show up in QGIS?
If you first add a table to QGIS from DB Manager and then you change the schema of that table in DB Manager by adding a table, the new column does not show up in the QGIS attribute table.  It doesn't seem to matter if you re-connect the database or add new versions of the layer, or even disconnect the database, close QGIS, start a new QGIS project, and re-connect the database.  This problem even persisted through making a new copy of the database!  The best solution I have thus far is to copy a new version of the table in your database: 
`CREATE TABLE newTableName AS SELECT columnsFromOldTable FROM oldTableName`
and then recover the geometry metadata:
`SELECT recovergeometrycolumn('newTableName', 'GeometryColumn', SRID, 'GEOMETRYTYPE')`

###Why won't my shapefile layer import from QGIS to SpatiaLite using DB Manager?
SpatiaLite creates a primary key column for each table it imports, and tries to name it `pk` by default. However, if your shapefile was previously exported from SpatiaLite, then it already has a `pk` column, and the conflict causes DB Manager to crash. There are two solutions to this:
1) delete the `pk` column from the shapefile before you import it.
*-or-*
2) while using the import layer tool in DB Manager, specify the primary key to use `cat` as a primary key, since it is of type `integer` and all the values are unique.

###Why do I get an error when I try to load a selection in DB Manager to the QGIS map?
DB Manager returns an error if a selection's geometry uses a custom projection that is not found in QGIS.  The best fix for this is hacking the QGIS `srs.db` database of projections, but students do not have permission to do so in the lab.  Instead, you can create a new table based on the selection (`CREATE TABLE tableName AS SELECT ...` ), `registergeometrycolumn()`, and add the resulting table to the map.

###Why doesn't my custom projection work?
This question could come from observing that the custom projection will not display in QGIS or from observing that a new column with the custom projection is not properly storing transformed coordinates.  The most common solutions I've seen are:  
1) Make sure you haven't accidentally switched latitude and longitude.  
2) Make sure you have included one and only one datum, either in the form of `+datum`, or a combination of `+ellps` and `+towgs84`.  Also note that these seem to be case-sensitive, i.e. `wgs84` is not the same as `WGS84`.