With the data obtained from WikiMiner Java, you can now prepare to use the WikiMiner Python.

WikiMiner Python is a program that create a model for wikification.

# Prepare data
## Create matrix on MATLAB
WikiMiner Python requires a numpy matrix to do the work. This matrix can be generated using MATLAB algorithms created by Raoni Ferreira and them convert it to numpy. The MATLAB algorithms use three files created by WikiMiner Java to generate the matrix: artigos-features.csv, grafo.csv and pares-features.csv.
The MATLAB codes are on utils/matlab-codes-revised. You will use the file utils/matlab-codes-revised/utils/preparePairsMOD.

```bash
The total lines of pares-features.csv must be N * N, as N is the total of id's of your dataset. For example, if you articlesSetID.csv has 3000 id's, so pares-features.csv must have 9000000 lines. This is nescessary to MATLAB algorithm. To check and complete your file, you can use the algorithm **complete_pares_features.py** on utils folder. The algorithm will copy the pares-features.csv as **pares-features (original).csv** and will use the other one.

### Set up the variables
| Variable  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  folder |  String |  Path to the pares-features.csv file and articlesSetId.csv file. |
```

### Set up the variables
| Variable  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  path_to_files |  String |  Path to where are the files: articlesSetID.csv, artigos-features.csv, pares-features.csv |

### Output
The algorithm output is a **.mat** file.


## Convert matlab matrix to numpy
After generate the matlab matrix file, you need to convert it to a numpy matrix file. This is what WikiMiner Python will use. Use the algorithm **matlab_to_numpy.py** on utils folder; this algorithm requires the matrix file generated on MATLAB, articlesSetID.csv and grafo.csv.

### Set up the variables
| Variable  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  path_to_sample |  String |  Path to where are the files: articlesSetID.csv and grafo.csv |
|       f     |   File  | This variable get the return of a function that load the **.mat** file. The function need the path to this file |
|  destin |  String |  Path to where the numpy matrix file will be saved. |


## Set ID dataset for train and test
WikiMiner Python requires text files containing the id's of articles that you will use for train and test. To create these, you can use the algorithm **create_train_set.py** on utils folder.

### Set up the variables
| Variable  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  output_path |  String |  Path to where are the files: articlesSetID.csv. This path will be used to save the texts files. |

# Set variables
The main program of WikiMiner Python is **WikiMiner - Python/Algorithms-to-Wikification-master/scripts/runWikiFactorModel.py**.<br/>
You need to set some variables here.

| Name  |  Type  |  Description  |
| ------------------- | ------------------- | ------------------- |
|  path_to_sample |  String | Path to where is the numpy matrix file. |
|  path_to_colection |  String | Path to where is the files containing the set os id's for train and test. See **Prepare data- Item 3** to know how to create these files. |

# Output
The program will create a text file containing info about the model. The file will be saved on the path that you defined on the path_to_colection variable.