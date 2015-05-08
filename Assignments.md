# Assignments:
***
## Azer:

### Assignment 1  
+ Print a single instance of the Plate class.  
**Due - 4/1/15**  

### Assignment 2  
+ Fix the issue with the comma and the space at the end of your string.  
+ Write the contents of a single instance of the Plate class to a csv file called test.csv.  
**Due - 4/9/15**   

### Assignment 3  
+ Write the contents of several instances of the Plate class to a csv file called test.csv  
--- You will have to generate your own Plates to test on. Basically you will need to construct a list of Plates.(create an empty list and append as many Plates to it as you want but more than two at least)  
--- Make sure you follow closely the format we talked about when writing to the csv file. Each plate should have all of its data printed on its own line. Don't worry about order right now, we will take care of that later.  
**Due - 4/18/15**  

### Assignment 4  
+ Determine appropriate columns and row names for the .csv file
+ Print column headers to the csv file
+ open the csv file in excel and verify everything is being rendered properly  
**Due - 5/2/15**  

### Assignment 5
- I have updated the Plate class to have an attribute called wellLabels, this is a list of strings that will be filled in after the XML file has been parsed. It initializes to a default value.  
+ Instead of the well labels we generated last week (remove that), print these wellLabels as the column header for each well data column.  
**Due - 5/16/15**  

***

## Shuaib:

### Assignment 1  
+ Begin parsing an xml file and print out the # of wells.  
**Due - 4/1/15**  

### Assignment 2  
+ Continue parsing the xml file and print out the text in the rawData tag of every well of the test.xml file.  
+ UPDATE: print out the text in the rawData tag of the 4th well only.  
**Due - 4/9/15**  

### Assignment 3  
+ Write a function called "getWellXML" that takes as input a well number and prints the data associated with that well in the 'test.xml' file.  
--- You need to make sure the well number is a valid well in the file (using the numOfWells we extracted earlier)  
--- Ex) if the user enters 1000 and there are only 10 wells in the file, print out an error message  
--- Write this function in the Parser.py file and call it a few times to test it on different well numbers (valid and invalid ones)  
**Due - 4/18/15**  

### Assignment 4  
+ Study the changes to the Parser.py file I made.
+ Write a function that takes as input the name of an xml file as a string. This function then parsers the XML file and prints out the number of wells in the XML file, and the contents of the rawData tag of every well in the XML file
--- the XML file will have the same format as the realData.xml file already in the repository  
**Due - 5/2/15** 

### Assignment 5  
+ Create an instance of the Plate class using some of the data in the realData.xml file.  
**Due - 5/14/15**  

***

Assignment 5 is the final solo assignment for each of you. We will then work together on finishing the Parser module and integrating the three modules.