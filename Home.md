# Welcome to the Q-and-A wiki!  
This is a wiki set up to ask questions and post answers regarding the technical challenges associated with using open-source geographic information systems.
## How can I add a question?
Go to the end of the document and add a new line, starting with h2, or two hash-tags.  Type a short title to your question.  Then start a new line and add more information.
### And how can I add a follow-up question or solution to a question?
Add a new line below the question, and start the line with h3, or three hash-tags, to post a title.  Then start a new line again, and add more information.
## Trouble with data types when adding joins to the QGIS map canvas from DB Manager
If you calculate a numeric field on the fly in a SELECT query and add the results to the QGIS map canvas, the data type might be registered as TEXT, making it impossible to use for mapping numerical data.  In this case, you're better off adding a new column in DB Manager with the correct data type and using UPDATE to make a permanent record of the calculation.  See Pre Lab 3, where we calculated DistJoin based on information selected from another table.
