With the data obtained from WikiMiner Java, you can now prepare to use the WikiMiner Python.

WikiMiner Python is a program that create a model for wikification.

# Prepare data
1. WikiMiner Python requires a numpy matrix to. This matrix can be generated using MATLAB algorithms created by Raoni Ferreira and them convert it to numpy. The MATLAB algorithms use three files created by WikiMiner Java to generate the matrix: artigos-features.csv, grafo.csv and pares-features.csv. After that, use the algorithm matlab_to_numpy on utils folder; this algorithm requires the matrix generated on MATLAB, articlesSetID.csv and grafo.csv.
2. WikiMiner Python requires that pares-features.csv total lines must be **N x N**, and N is the total of articles selected on WikiMiner Java. To do this work, you can use the algorithm **complete_pares_features.py** on utils folder. Nota that this algorithm need the articlesSetID.csv file too.
3. WikiMiner Python requires text files containing the id's of articles that will use for train and test. To do this work, you can use the algorithm **create_train_set.py** on utils folder.

# Set variables
The main program of WikiMiner Python is WikiMiner - Python//Algorithms-to-Wikification-master/scripts/runWikiFactorModel.py.<br/>
You need to set some variables here.

| Name  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  path_to_sample |  String | Path to where is the numpy matrix file. |
|  path_to_colection |  String | Path to where is the files containing the set os id's for train and test. See **Prepare data- Item 3** to know how to create these files. |

# Output
The program will create a text file containing info about the model. The file will be saved on the path that you defined on the path_to_colection variable.