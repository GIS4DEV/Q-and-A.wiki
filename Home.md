# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.
## How can I add a question?
Go to the end of the document and add a new line, starting with h2, or two hash-tags.  Type a short title to your question.  Then start a new line and add more information.
### And how can I add a follow-up question or solution to a question?
Add a new line below the question, and start the line with h3, or three hash-tags, to post a title.  Then start a new line again, and add more information.
## I can't map a field from a database with Graduated Symbols in QGIS
This is probably caused by the field being recognized as a data type other than a number.  Double check the fields in the layer's properties to make sure it's the right data type.  Then double check the column's data type in the database.  Remember to specify the data type when you create a new column in the database.

If you have calculated a numeric field on the fly in a SELECT query and added the results to the QGIS map canvas, the data type might be registered as TEXT, making it impossible to use for mapping numerical data.  In this case, you're better off adding a new column in DB Manager with the correct data type and using UPDATE to make a permanent record of the calculation.  See Pre Lab 3, where we calculated DistJoin based on information selected from another table.