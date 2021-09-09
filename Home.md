Welcome to the 5222---Feature-Engineering wiki!

The assignment consists of in total of 5 steps. 
In the first step, the Raw data set BBC is already available as mentioned and taken the article related to Autonomous cars and then created the text documents related to it.

The created text files are kept in the folder called the "Autonomous cars".

The text data that is defined to the Autonomous Cars is given as input to the "Dataset Creation" step which creates the ".csv" file which is the heart of the project which the real dataset created.

The Dataset created is given as the input for the "Exploring Data Analysis" step which processes the given dataset and generates the ".pickle" file.
Basically, Pickle in Python is primarily used in serializing and deserializing a Python object structure. In other words, it’s the process of converting a Python object into a byte stream to store it in a file/database, maintain program state across sessions or transport data over the network.
The pickle file which is created in this step is given as the input to the next "Feature Engineering" step which processes the data and gives out the X-train, Y-train, X-test, and Y-test files which play a major role for the further steps and along with all the data is represented in the graphical format which defines the TF and IDF data.
![Data Distribution](https://github.com/gajulatejaswini3/5222---Feature-Engineering/blob/main/Data_Distribution.PNG)

![Data Length By Category](https://github.com/gajulatejaswini3/5222---Feature-Engineering/blob/main/Data_Length_By_Category.PNG)

![File Classification](https://github.com/gajulatejaswini3/5222---Feature-Engineering/blob/main/File_Classification.PNG)

![Plot Data](https://github.com/gajulatejaswini3/5222---Feature-Engineering/blob/main/Polt_Data.PNG)

The X-train, Y-train, X-test, and Y-test files are given as input to the Model Training step where the output is not generated where in the last step of the entire process of the 4th flow where the two inputs were needed and we have been stuck in that step which is generating the only one value which is generating the problem for the final output.

For generating the CSV file in the first step we used the "R studio" and remaining all the steps we have installed the Anaconda in that we have the Jupiter notebook and used it for the remaining process.



